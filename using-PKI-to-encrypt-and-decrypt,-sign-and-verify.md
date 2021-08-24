refer to https://www.golinuxcloud.com/openssl-create-certificate-chain-linux/

`mkdir certs private;echo 01 > serial;touch index.txt;echo "pjiang" mypass.enc`
 
`openssl genrsa -des3 -passout file:mypass.enc -out private/cakey.pem 4096`

`openssl rsa -noout -text -in private/cakey.pem -passin file:mypass.enc`

`openssl req -new -x509 -days 3650 -passin file:mypass.enc -config ./openssl.cnf -extensions v3_ca -key private/cakey.pem -out `
`certs/cacert.pem`

`openssl x509 -in certs/cacert.pem -out certs/cacert.pem -outform PEM`

`openssl x509 -noout -text -in certs/cacert.pem`

 `openssl genrsa -des3 -passout file:mypass.enc -out intermediate/private/intermediate.cakey.pem 4096`

 `openssl req -new -sha256 -config ./intermediate/openssl.cnf -passin file:mypass.enc  -key intermediate/private/intermediate.cakey.pem -out intermediate/csr/intermediate.csr.pem`

 `openssl ca -config ./openssl.cnf -extensions v3_intermediate_ca -days 7000 -notext -batch -passin file:mypass.enc -in intermediate/csr/intermediate.csr.pem -out intermediate/certs/intermediate.cacert.pem`


`openssl x509 -noout -text -in intermediate/certs/intermediate.cacert.pem`

`openssl verify -CAfile certs/cacert.pem intermediate/certs/intermediate.cacert.pem`

`openssl x509 -in intermediate/certs/intermediate.cacert.pem -out intermediate/certs/intermediate.cacert.pem -outform PEM`

`cat intermediate/certs/intermediate.cacert.pem certs/cacert.pem > intermediate/certs/ca-chain-bundle.cert.pem`

`openssl verify -CAfile certs/cacert.pem intermediate/certs/ca-chain-bundle.cert.pem `


`openssl verify -CAfile certs/cacert.pem intermediate/certs/ca-chain-bundle.cert.pem `

#extract public key from certificate 

`openssl x509 -pubkey -noout -in intermediate.cacert.pem  > pubkey.pem`

#encrypt file with public key

`openssl rsautl -encrypt -inkey ./certs/pubkey.pem -pubin -in ../test.txt -out ../test.txt.enc`

#decrypt file  with private key

`openssl rsautl -decrypt -inkey ./private/intermediate.cakey.pem -in ../test.txt.enc  -out ../test.txt.new`


#digital sign with private key, output file is sign.txt.sha256

`openssl dgst -sha256 -sign ./private/intermediate.cakey.pem -out ./sign.txt.sha256 ../test.txt`

#ditigal verify with public key, input signature sign.txt.sha256, orignal file test.txt

`openssl dgst -sha256 -verify certs/pubkey.pem  -signature sign.txt.sha256 ../test.txt`