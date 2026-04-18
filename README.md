# NS
import java.security.*;
import java.util.Base64;

public class DigitalSignatureExample {

    public static void main(String[] args) throws Exception {

        // 1. Key Pair generate (Public + Private)
        KeyPairGenerator keyGen = KeyPairGenerator.getInstance("RSA");
        keyGen.initialize(2048);
        KeyPair pair = keyGen.generateKeyPair();

        PrivateKey privateKey = pair.getPrivate();
        PublicKey publicKey = pair.getPublic();

        // 2. Message
        String message = "Hello, this is a digital signature test!";
        byte[] messageBytes = message.getBytes();

        // 3. Sign the message
        Signature signature = Signature.getInstance("SHA256withRSA");
        signature.initSign(privateKey);
        signature.update(messageBytes);
        byte[] digitalSignature = signature.sign();

        System.out.println("Original Message: " + message);
        System.out.println("Digital Signature: " + Base64.getEncoder().encodeToString(digitalSignature));

        // 4. Verify the signature
        Signature verifySig = Signature.getInstance("SHA256withRSA");
        verifySig.initVerify(publicKey);
        verifySig.update(messageBytes);

        boolean isVerified = verifySig.verify(digitalSignature);

        System.out.println("Signature Verified: " + isVerified);
    }
}
