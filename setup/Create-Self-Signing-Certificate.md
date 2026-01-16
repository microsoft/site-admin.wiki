A certificate will need to be provided for production. For dev/test purposes, you can create a self-signing certificate for the application registration and function app.

### Step 1: Create Certificate

> 1. Open PowerShell
> 2. Review the script below and validate the $pfxOutputPath location for where you want to store the certificate

```ps
$certname = "CN=SPARKAutomation"
$certPath = "Cert:\CurrentUser\My"
$pfxOutputPath = "C:\certs\SPARKAutomation_PnP.pfx"
$pfxPassword = ConvertTo-SecureString -String "Sp@rkAutom8tion" -Force -AsPlainText
$cert = New-SelfSignedCertificate `
    -Subject $certname `
    -CertStoreLocation $certPath `
    -KeyExportPolicy Exportable `
    -KeySpec Signature `
    -KeyLength 2048 `
    -HashAlgorithm SHA256 `
    -NotAfter (Get-Date).AddYears(2)
Export-PfxCertificate `
    -Cert $cert `
    -FilePath $pfxOutputPath `
    -Password $pfxPassword
```

---

## Step 2: Export .CER File

> 1. From the start menu, type in `mmc` and open it

<div align="center"><a href="./images/pnp-mmc.png">
<img src="./images/pnp-mmc.png" alt="Run MMC" width="auto" height="400px">
</a></div>

---

{:start="2"}
> 2. Click on `File` and then `Add/Remove Snap-in...`

<div align="center"><a href="./images/pnp-mmc-snapin.png">
<img src="./images/pnp-mmc-snapin.png" alt="Add Snapin" width="auto" height="400px">
</a></div>

---

{:start="3"}
> 3. Select `Certificates` and click on `Add`
> 4. Select `My user account` and click on `Finish`
> 5. Click on `OK`

<div align="center"><a href="./images/pnp-mmc-certs.png">
<img src="./images/pnp-mmc-certs.png" alt="Add Certificates" width="auto" height="400px">
</a></div>

---

{:start="6"}
> 6. Expand `Personal` and click on `Certificates`
> 7. Right-click on the `SPARK Automation` certificate you created earlier in this section
> 8. Select `All Tasks` and click on `Export...`

<div align="center"><a href="./images/pnp-mmc-cert-export.png">
<img src="./images/pnp-mmc-cert-export.png" alt="Export Certificate" width="auto" height="400px">
</a></div>

---

{:start="9"}
> 9. Walk through the export wizard by clicking on `Next` using the default properties

> [!NOTE]
> Refer to the table below for the wizard selections.

| Selections |
| --- |
| No, do not export the private key |
| DER encoded binary X.509 (.CER) |
| C:\certs\SPARKAutomation_PnP.cer |

---