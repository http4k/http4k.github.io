# AWS: KMS


```kotlin
dependencies {
    
    implementation(platform("org.http4k:http4k-bom:6.61.0.0"))

    implementation("org.http4k:http4k-connect-amazon-kms")
    implementation("org.http4k:http4k-connect-amazon-kms-fake")
}
```


The KMS connector provides the following Actions:

     *  CreateKey
     *  Decapsulate
     *  DescribeKey
     *  Decrypt
     *  Encapsulate
     *  Encrypt
     *  GetPublicKey
     *  ListKeys
     *  ScheduleKeyDeletion
     *  Sign
     *  Verify

### Example usage





```kotlin
package content.ecosystem.connect.reference.amazon.kms

import dev.forkhandles.result4k.Result
import dev.forkhandles.result4k.valueOrNull
import org.http4k.aws.AwsCredentials
import org.http4k.client.JavaHttpClient
import org.http4k.connect.RemoteFailure
import org.http4k.connect.amazon.core.model.Region
import org.http4k.connect.amazon.kms.FakeKMS
import org.http4k.connect.amazon.kms.Http
import org.http4k.connect.amazon.kms.KMS
import org.http4k.connect.amazon.kms.action.Decrypted
import org.http4k.connect.amazon.kms.action.Encrypted
import org.http4k.connect.amazon.kms.action.KeyCreated
import org.http4k.connect.amazon.kms.createKey
import org.http4k.connect.amazon.kms.decrypt
import org.http4k.connect.amazon.kms.encrypt
import org.http4k.connect.amazon.kms.model.KeySpec.Companion.SYMMETRIC_DEFAULT
import org.http4k.connect.amazon.kms.model.KeyUsage.Companion.ENCRYPT_DECRYPT
import org.http4k.connect.model.Base64Blob
import org.http4k.core.HttpHandler
import org.http4k.filter.debug

const val USE_REAL_CLIENT = false

fun main() {
    // we can connect to the real service or the fake (drop in replacement)
    val http: HttpHandler = if (USE_REAL_CLIENT) JavaHttpClient() else FakeKMS()

    // create a client
    val client = KMS.Http(Region.of("us-east-1"), { AwsCredentials("accessKeyId", "secretKey") }, http.debug())

    // all operations return a Result monad of the API type
    val createdKeyResult: Result<KeyCreated, RemoteFailure> = client.createKey(SYMMETRIC_DEFAULT, ENCRYPT_DECRYPT)
    val key: KeyCreated = createdKeyResult.valueOrNull()!!

    // we can encrypt some text...
    val encrypted: Encrypted = client.encrypt(key.KeyMetadata.KeyId, Base64Blob.encode("hello"))
        .valueOrNull()!!
    println(encrypted.CiphertextBlob.decoded())

    // and decrypt it again!
    val decrypted: Decrypted = client.decrypt(key.KeyMetadata.KeyId, encrypted.CiphertextBlob).valueOrNull()!!
    println(decrypted.Plaintext.decoded())
}

```



### Post-quantum signing with ML-DSA

KMS signs up to 4096 bytes. For a larger message, compute its mu locally and sign that with `MessageType.EXTERNAL_MU`.





```kotlin
package content.ecosystem.connect.reference.amazon.kms

import dev.forkhandles.result4k.valueOrNull
import org.bouncycastle.asn1.x509.SubjectPublicKeyInfo
import org.bouncycastle.crypto.digests.SHAKEDigest
import org.bouncycastle.jce.provider.BouncyCastleProvider
import org.http4k.aws.AwsCredentials
import org.http4k.connect.amazon.core.model.Region
import org.http4k.connect.amazon.kms.FakeKMS
import org.http4k.connect.amazon.kms.Http
import org.http4k.connect.amazon.kms.KMS
import org.http4k.connect.amazon.kms.createKey
import org.http4k.connect.amazon.kms.getPublicKey
import org.http4k.connect.amazon.kms.sign
import org.http4k.connect.amazon.kms.verify
import org.http4k.connect.amazon.kms.model.KeySpec.Companion.ML_DSA_65
import org.http4k.connect.amazon.kms.model.KeyUsage.Companion.SIGN_VERIFY
import org.http4k.connect.amazon.kms.model.MessageType.Companion.EXTERNAL_MU
import org.http4k.connect.amazon.kms.model.MessageType.Companion.RAW
import org.http4k.connect.amazon.kms.model.SigningAlgorithm.Companion.ML_DSA_SHAKE_256
import org.http4k.connect.model.Base64Blob
import java.security.KeyFactory
import java.security.Signature
import java.security.spec.X509EncodedKeySpec

fun main() {
    val kms = KMS.Http(Region.of("us-east-1"), { AwsCredentials("accessKeyId", "secretKey") }, FakeKMS())

    val keyId = kms.createKey(ML_DSA_65, SIGN_VERIFY).valueOrNull()!!.KeyMetadata.KeyId

    // KMS signs a message of up to 4096 bytes directly
    val token = Base64Blob.encode("a short message")
    val signed = kms.sign(keyId, token, ML_DSA_SHAKE_256, MessageType = RAW).valueOrNull()!!
    println(kms.verify(keyId, token, signed.Signature, ML_DSA_SHAKE_256, RAW).valueOrNull()!!.SignatureValid)

    // for a larger message, compute its 64-byte mu (FIPS 204) locally and ask KMS to sign that
    val publicKey = kms.getPublicKey(keyId).valueOrNull()!!.PublicKey.decodedBytes()
    val largeMessage = ByteArray(10_000) { it.toByte() }

    val mu = Base64Blob.encode(mu(publicKey, largeMessage))
    val signature = kms.sign(keyId, mu, ML_DSA_SHAKE_256, MessageType = EXTERNAL_MU).valueOrNull()!!.Signature

    // the result is a normal ML-DSA signature over the whole message
    println(verifyLocally(publicKey, largeMessage, signature.decodedBytes()))
}

// mu = SHAKE256(SHAKE256(pk, 64) || 0x00 || 0x00 || message, 64): pure ML-DSA with an empty context
private fun mu(publicKeyInfo: ByteArray, message: ByteArray): ByteArray {
    val rawPublicKey = SubjectPublicKeyInfo.getInstance(publicKeyInfo).publicKeyData.bytes
    return shake256(shake256(rawPublicKey) + byteArrayOf(0, 0) + message)
}

private fun shake256(input: ByteArray) = ByteArray(64).also {
    SHAKEDigest(256).apply { update(input, 0, input.size) }.doFinal(it, 0, it.size)
}

private fun verifyLocally(publicKeyInfo: ByteArray, message: ByteArray, signature: ByteArray): Boolean {
    val provider = BouncyCastleProvider()
    val key = KeyFactory.getInstance("ML-DSA", provider).generatePublic(X509EncodedKeySpec(publicKeyInfo))
    return Signature.getInstance("ML-DSA", provider).run {
        initVerify(key)
        update(message)
        verify(signature)
    }
}

```



### Post-quantum key encapsulation with ML-KEM





```kotlin
package content.ecosystem.connect.reference.amazon.kms

import dev.forkhandles.result4k.valueOrNull
import org.http4k.aws.AwsCredentials
import org.http4k.connect.amazon.core.model.Region
import org.http4k.connect.amazon.kms.FakeKMS
import org.http4k.connect.amazon.kms.Http
import org.http4k.connect.amazon.kms.KMS
import org.http4k.connect.amazon.kms.createKey
import org.http4k.connect.amazon.kms.decapsulate
import org.http4k.connect.amazon.kms.encapsulate
import org.http4k.connect.amazon.kms.model.EncapsulationAlgorithm.Companion.ML_KEM
import org.http4k.connect.amazon.kms.model.KeySpec.Companion.ML_KEM_768
import org.http4k.connect.amazon.kms.model.KeyUsage.Companion.ENCAPSULATE_DECAPSULATE

fun main() {
    val kms = KMS.Http(Region.of("us-east-1"), { AwsCredentials("accessKeyId", "secretKey") }, FakeKMS())

    val keyId = kms.createKey(ML_KEM_768, ENCAPSULATE_DECAPSULATE).valueOrNull()!!.KeyMetadata.KeyId

    // encapsulating gives a shared secret, and a ciphertext to send to the key's owner
    val encapsulated = kms.encapsulate(keyId, ML_KEM).valueOrNull()!!

    // decapsulating the ciphertext gives the same shared secret
    val decapsulated = kms.decapsulate(keyId, encapsulated.SharedSecretCiphertextBlob, ML_KEM).valueOrNull()!!

    println(decapsulated.SharedSecret == encapsulated.SharedSecret)
}

```



The client APIs utilise the `http4k-platform-aws` module for request signing, which means no dependencies on the incredibly fat
Amazon-SDK JARs. This means this integration is perfect for running Serverless Lambdas where binary size is a
performance factor.

The FakeKMS signs, verifies and encapsulates with real keys. `Encrypt` and `Decrypt` only reverse the bytes.

### Default Fake port: 45302

To start:





```kotlin
package content.ecosystem.connect.reference.amazon.kms

import org.http4k.chaos.start
import org.http4k.connect.amazon.kms.FakeKMS

val kms = FakeKMS().start()

```



