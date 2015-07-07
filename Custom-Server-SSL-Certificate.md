A custom server certificate can be used with a Enterprise subscription. This allows using a signed certificate to access the web interface without a invalid certificate warning. The certificate can be changed in the Settings. After the certificate is changed all hosts in the Pritunl cluster must be restarted.

### Reset SSL Certificate

If a certificate is entered incorrectly the server will not start. To reset the certificate run `pritunl reset-ssl-cert` then restart all the hosts in the Pritunl cluster.