Cert-Tool is a command-line application that allows you to generate cross platform self-signed certificates without having to use Powershell, Java's keytool or even worse OpenSSL.

Cert-Tool require npm to work. This can be downloaded [here](https://www.npmjs.com/get-npm).

**NOTE**: At the time of writing, cert-tool is not available through npmjs.com -- But we are working hard to get this done, as soon as possible. See `Getting Started` for Installation.

## Getting Started:
Simply, git clone this repo
> $ git clone git@github.com:PaperCutSoftware/cert-tool.git

Navigate to the cert-tools directory
> $ cd ~/Documents/cert-tool

Install via NPM:
> $ npm i -g

Start using cert-tools!
> $ cert-tools --help

Cert-tool is useful for simplifying an end-to-end TLS implementation, like we did with our Network Payment API.

We currently have two examples of how to set up your Web based server implementations with with TLS - in C# and Python. 
These can currently be found here:

https://github.com/PaperCutSoftware/PaymentSystems/tree/BETA-network-payment-API/payment-gateways/network-payment-API

## Using Cert-Tool

### Basic
E.g You are trying to generate a certificate for a local environment (i.e. localhost or 127.0.0.1)

Simply,
> $ cert-tool -t PEM/PFX -p [password required for PFX format]

### Advanced
E.g You are trying to set up TLS between two entities on a Network

> $ cert-tool cert-tool -t PEM/PFX -p [password required for PFX format] -i [IP of external server]

You can also point to a hostname:
> $ cert-tool cert-tool -t PEM/PFX -p [password required for PFX format] -h [Hostname of external server]

### Usage
```
cert-tool v1.0.1
Usage: cert-tool -t <certficiate type>

Options:
  --help          Show help                                            [boolean]
  --version       Show version number                                  [boolean]
  -f, --file      The name of the certificate file(s)                   [string]
  -t, --type      The module type to generate the certificate for
                                     [string] [required] [choices: "pem", "pfx"]
  -o, --output    The output directory for the certificates             [string]
  -c, --combined  Whether to combine certificate and key in the same file(PEM
                  certificate type only)                               [boolean]
  -p, --password  The password for our pfx file                         [string]
  -i, --ip        Sets the IP of subject alternate name, if null it will be set
                  to your external IP                                   [string]
  -h, --hostname  Sets the hostname of the subject alternate name       [string]
```

## Notes/Caveats

* Most browsers will complain about self-signed certificates, so to combat this you will need to add the certificate to your OS Keystore and trust it; Double click on the PEM or PFX file that gets generated -- This will add the certificate to our OS Keystore and tell your browser this is a valid certificate 

* Make sure you set it as a trusted certificate, but adding it to the Trusted CA Root in Windows or by setting 'Always Trust' in Keychain Access on Mac.

* Testing tools like Postmam also complain about self-signed certificates, to get past issues like this you may have to disable SSL verification
* You will need to make sure the the certificate covers all IPs/Hostnames of the server you are trying to access. At the time of writing, you can only configure the certificate to have local endpoints, as well as one one external IP and one external hostname. 
* For example, if your certificate only covers localhost and you try to access the web server through 127.0.0.1, you will get an Invalid certificate error.


If you have any questions, concerns or feedback on this tool, please send an email to integration-dev-support@papercut.com or submit a Pull Request!
