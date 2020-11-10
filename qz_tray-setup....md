see:
https://www.zen-cart.com/showthread.php?224252-qz-print-tray-2-0-7-and-printing-from-admin&p=1348113#post1348113

okay silent printing.... first thing, you need 2 files, a private key and public key. look up openssl... 

Code:
```
openssl req -newkey rsa:2048 -nodes -keyout key.pem -x509 -days 365 -out certificate.pem
//new one
openssl req -new -newkey rsa:2048 -sha256 -days 1000 -nodes -x509 -keyout server.key -out server.crt

```
the server.key should NOT be accessible via a web browser. the server.crt MUST be, and in the code for 
`function placeAdminQZTrayHeaders()`, it must be in the root of the site.  that way the admin stays hidden.

now you can put both the files into the configure file on the admin side.

```
        qz.security.setCertificatePromise(function (resolve, reject) {
            $.ajax({url: "/server.crt", cache: false, dataType: "text"}).then(resolve, reject);
        });
```

assuming you serve your site from /var/yoursite/www, put the key file above the www. in this example, i will use /var/yoursite/crt. so the two files are now here:

/var/yoursite/www/server.crt
/var/yoursite/crt/server.key

now modify your php code from above as such.

PHP Code:
```
        <script type="text/javascript" src="includes/javascript/rsvp-3.1.0.min.js"></script>
        <script type="text/javascript" src="includes/javascript/sha-256.min.js"></script>
        <script type="text/javascript" src="includes/javascript/qz-tray.js"></script>
        <script>
            qz.security.setSignaturePromise(function (toSign) {
                return function (resolve, reject) {
                    $.post("includes/assets/sign-message.php", {request: toSign}).then(resolve, reject);
                };
            });
            qz.security.setCertificatePromise(function (resolve, reject) {
                $.ajax({url: "/server.crt", cache: false, dataType: "text"}).then(resolve, reject);
            });
        </script> 
```
create the following script:

YOUR_ADMIN/includes/assets/sign-message.php

PHP Code:
```
$KEY = '/var/yoursite/crt/server.key';
//$PASS = 'S3cur3P@ssw0rd';

$req = $_POST['request'];
$privateKey = openssl_get_privatekey(file_get_contents($KEY) /*, $PASS */);

$signature = null;
openssl_sign($req, $signature, $privateKey);

if ($signature) {
    header("Content-type: text/plain");
    echo base64_encode($signature);
    exit(0);
}

echo '<h1>Error signing message</h1>';
exit(1);
``` 

in you get a valid signature, you should be golden, although it seems this last part always gets screwed up!

finally, in your qz-tray.properties, add

authcert.override=C:\home\username\whatever\server.crt

or

authcert.override=C\:\\ProgramData\\qz\\ssl\\server.crt

you will need to make a copy of the public key on the local machine running qz-tray, and place it in that directory.

see: https://qz.io/wiki/signing-messages
