Running Journey using the automatically generated SSL certificate is fine for testing purposes. But once you are running Journey in production, you want a certificate signed by an authority that's trusted by browsers and operating systems.

Unfortunately, that'll cost you at most places. Comodo for example charges $100 for a certificate that's valid for one year. ~~The Internet Security Research Group is working on [fixing that](https://letsencrypt.org), but at the time of writing that certificate authority isn't available.~~ Let's Encrypt is now open for anyone to use. Learn more at <https://letsencrypt.org>

An alternative is [StartSSL](https://www.startssl.com). StartSSL will issue a certificate for your domain that's valid for one year, free of charge. You will still have to pay them to revoke the certificate should something like [Heartbleed](http://heartbleed.com) happen again, but for now it's your only shot at a free and widely trusted server certificate.

Sign up with [StartSSL](https://www.startssl.com) and generate the server certificate and private key for your domain. Read the instructions carefully or consult one of the many tutorials out there that show you how to use StartSSL.

In the following, we will assume you saved the server certificate as "cert.pem" and the private key as "key.pem".

Your server private key might be protected by a passphrase. Check by opening "key.pem" in a text editor. If it is indeed encrypted, you'll see something like this at the top:

    Proc-Type: 4,ENCRYPTED

To remove the passphrase from your private key, use this OpenSSL command:

    openssl rsa -in key.pem -out key_unencrypted.pem

Finally, you'll need to append the StartSSL Intermediate CA and the StartSSL Root CA to "cert.pem".

Download the "[Class 1 Intermediate Server CA](https://www.startssl.com/certs/sub.class1.server.ca.pem)" and "[StartCom Root CA (PEM encoded)](https://www.startssl.com/certs/ca.pem)" from the StartSSL Tool Box (Log In > Tool Box > StartCom CA Certificates) and place the files into the same folder as your "cert.pem". Using Linux or Mac OS X, run:

    cat cert.pem sub.class1.server.ca.pem ca.pem > cert_combined.pem

Using Windows, run:

    type cert.pem sub.class1.server.ca.pem ca.pem > cert_combined.pem

Now take "cert\_combined.pem" and "key\_unencrypted.pem", rename them to "cert.pem" and "key.pem", and place them in your-journey-folder/content/https/.

That's it! Run Journey as you normally would and your StartSSL certificate will be used automatically.
