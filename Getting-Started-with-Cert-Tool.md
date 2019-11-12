We noticed that the biggest barrier to entry for using our new Payment Gateway API was getting TLS setup and interacting with the PaperCut server.

We thought long and hard about how we could alleviate some of these barriers of TLS in a cross-platform manner and we call it cert-tools.

Cert-tools is a command-line application that allows you to generate all the required SSL certificates without having to use Powershell or even worse OpenSSL.

This aims to solve cross-platform certificate generation and take the pain away from using complicated commands like OpenSSL, java’s key tool, etc.

NOTE: Cert-tools requires npm to work. This can be downloaded here

Simply, git clone our PaymentSystem’s repository:
> $ git clone git@github.com:PaperCutSoftware/PaymentSystems.git

Navigate to the cert-tools directory
> $ cd ~/Documents/PaymentSystems/cert-tools

Install via NPM:
> $ npm i -g

Start using cert-tools!
> $ cert-tools --help

NOTE: The C# module requires a PFX certificate to operate, while the python module requires the PEM format. These options can be specified in the tool via the -t option:
> $ cert-tools -t PFX/PEM

Cert-tools will do all the heavy lifting of generating valid self-signed certificates.
We now need to trust the certificate in our client(PaperCut) and our Payment Transaction Server.

Most browsers will complain about self-signed certificates, so to combat this you will need to add the certificate to your OS Keystore and trust it; Double click on the PEM or PFX file that gets generated -- This will add the certificate to our OS Keystore and tell your browser this is a valid certificate 

**IMPORTANT:** Make sure you set it as a trusted certificate, but adding it to the Trusted CA Root in Windows or by setting 'Always Trust' in Keychain Access on Mac. 

Next, we need to add the certificate to our client (From step 2 onwards):

https://www.papercut.com/support/resources/manuals/ng-mf/common/topics/tools-ssl-key-generation-certificate-authority-import-new.html


We currently have two examples of how to set up your payment transaction server with TLS. 
These can currently be found here:

https://github.com/PaperCutSoftware/PaymentSystems/tree/BETA-network-payment-API/payment-gateways/network-payment-API


If you have any questions, concerns or feedback on this tool, please send an email to integration-dev-support@papercut.com or submit a Pull Request!
