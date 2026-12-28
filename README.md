# passportcerts

Background: [Insecure RSA Keys in China's Passport-issuing certificates (Dec 28, 2026)](https://blog.hboeck.de/archives/911-Insecure-RSA-Keys-in-Chinas-Passport-issuing-certificates.html)

Found with [badkeys](https://badkeys.info/) and [fastgcd](https://factorable.net/resources.html).

## 20 certificates affected by Fermat Factorization vulnerability (China)

```
subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140029-14-20160504081945
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=35DC5A6EC7F04FBC
notBefore=2016-05-04 08:18:24Z
notAfter=2026-12-28 08:18:24Z
sha256 Fingerprint=DF:56:DC:2E:2A:9A:CC:56:BB:43:D7:F1:EF:ED:C0:AB:D8:66:67:AA:57:E6:54:1E:7D:FE:6D:49:2D:BB:3B:0C

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140035-14-20211206050439
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=52DA0F975A1C2F29
notBefore=2021-12-06 03:29:48Z
notAfter=2032-07-31 03:29:48Z
sha256 Fingerprint=23:C2:FE:8A:CE:EF:26:25:A1:65:6B:90:C9:E3:24:5C:42:B4:A5:3E:2C:99:09:48:B4:34:49:59:8C:38:AB:5B

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140037-14-20190122060946
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=5B29E47D9CA6BFF2
notBefore=2019-01-22 03:09:00Z
notAfter=2029-09-16 03:09:00Z
sha256 Fingerprint=CD:07:FD:8D:36:7F:07:AA:C3:18:F9:BA:81:0A:B0:5C:E7:E0:EE:AF:91:72:68:E9:2A:AE:B4:12:E1:9F:DA:63

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140039-14-20180623103327
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=14CC5C672C70F037
notBefore=2018-06-23 07:49:02Z
notAfter=2029-02-15 07:49:02Z
sha256 Fingerprint=32:E0:CB:BD:22:A3:9F:B4:FF:EC:7A:8D:20:AA:DB:30:62:4D:51:91:46:BD:03:CC:8C:58:54:0D:F8:DB:E6:D7

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140050-14-20230101112434
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=1075D04C83EDC4CC
notBefore=2023-01-01 11:21:05Z
notAfter=2033-08-26 11:21:05Z
sha256 Fingerprint=37:09:CA:84:C0:F4:36:52:84:9C:87:E3:97:24:78:F0:A7:A7:F9:11:32:50:00:C3:C2:7D:7B:0B:76:3B:D7:CC

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140054-14-20240719070827
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=6E560B451FC2595D
notBefore=2024-07-19 07:12:43Z
notAfter=2035-03-14 07:12:43Z
sha256 Fingerprint=38:F0:A1:10:AD:7A:A5:55:9A:F4:87:7F:8F:65:0B:3E:05:94:59:CA:EB:B6:11:4E:8D:28:E8:8A:5A:3F:83:34

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140075-14-20240615161101
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=327599C95CA7D131
notBefore=2024-06-15 16:55:01Z
notAfter=2035-02-08 16:55:01Z
sha256 Fingerprint=03:0C:0A:3B:2E:9B:88:1E:2B:4D:8A:48:14:25:61:0F:B9:8F:AB:F5:D5:54:E7:00:28:C6:D9:47:1A:0D:BD:68

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140083-14-20171213021521
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=27F6BC1F57BD2EC9
notBefore=2017-12-13 01:55:10Z
notAfter=2028-08-07 01:55:10Z
sha256 Fingerprint=B2:34:70:43:19:23:79:1E:8C:21:E9:B0:9C:15:8F:B6:A0:E5:55:7F:83:10:41:EF:FE:FB:72:CA:83:C4:E6:F2

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140083-14-20180326023721
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=451CB37BA68CC39C
notBefore=2018-03-26 02:19:11Z
notAfter=2028-11-18 02:19:11Z
sha256 Fingerprint=8F:69:E3:15:A5:96:23:19:43:E1:D6:C2:49:58:6D:54:0D:1F:B6:A3:BD:85:C8:00:B0:75:9D:BB:55:64:CF:12

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140086-14-20240515083826
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=33E7B6FAA0176652
notBefore=2024-05-15 09:54:20Z
notAfter=2035-01-08 09:54:20Z
sha256 Fingerprint=F7:48:BA:48:FD:B8:C5:50:A6:05:FF:84:68:A8:01:A1:DA:7C:31:B2:11:75:05:9A:56:66:A9:0C:04:21:A6:E5

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140086-14-20240516081709
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=5E8C6B3EF2A23C22
notBefore=2024-05-16 09:34:34Z
notAfter=2035-01-09 09:34:34Z
sha256 Fingerprint=4F:A0:F4:5B:6D:98:E4:4B:54:7F:64:51:57:32:16:4D:BE:A5:4E:F7:FC:C3:4E:6B:19:66:BC:0A:3B:7A:C8:C2

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140089-14-20190531073445
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=1F89706EE06852FB
notBefore=2019-05-31 08:11:31Z
notAfter=2030-01-23 08:11:31Z
sha256 Fingerprint=F6:C9:D1:AA:36:6D:19:B2:01:65:56:BE:8A:22:84:24:DC:AA:87:02:2E:49:35:F1:06:1F:E6:9D:99:35:C1:DF

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140093-14-20181026092735
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=7B2BF45CFCB91B6E
notBefore=2018-10-26 09:27:31Z
notAfter=2029-06-20 09:27:31Z
sha256 Fingerprint=C9:74:DA:54:50:F8:AD:1C:F1:35:D0:3A:DD:7E:32:E2:05:CD:00:1C:63:B8:BC:04:F9:2C:6A:23:7A:46:DC:02

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140093-14-20190124092846
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=1F0053CE6766A0EB
notBefore=2019-01-24 09:29:45Z
notAfter=2029-09-18 09:29:45Z
sha256 Fingerprint=8E:BF:0C:CE:F7:0A:72:7A:52:64:07:30:AA:6C:54:BF:05:E7:CD:E2:51:B2:69:C3:C6:28:9B:F5:0D:46:6C:B6

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140100-14-20240112161700
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=6673F8423566FE2A
notBefore=2024-01-12 17:31:47Z
notAfter=2034-09-06 17:31:47Z
sha256 Fingerprint=B1:D7:20:84:49:23:6B:E4:10:CC:79:41:2C:FD:61:D1:B5:4D:E3:44:1B:D5:33:76:BE:7D:94:19:5B:DD:EA:F3

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0170007-14-20171215063836
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=2945F906529705F6
notBefore=2017-12-15 07:06:30Z
notAfter=2028-05-11 07:06:30Z
sha256 Fingerprint=79:B9:01:95:65:C3:AC:73:F1:83:90:34:38:7C:33:46:C7:67:20:90:70:26:ED:7F:2C:24:47:0B:BB:37:3E:F1

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0170038-14-20210216115531
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=76B037AACDF1585E
notBefore=2021-02-16 08:49:38Z
notAfter=2031-10-12 08:49:38Z
sha256 Fingerprint=70:20:45:3B:38:14:67:C6:2D:28:91:45:6E:F2:E7:46:AB:53:1F:49:AF:11:66:AE:D1:09:3A:71:49:1C:5B:97

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0170046-14-20190531023223
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=226F0CDA63F6CC87
notBefore=2019-05-31 02:48:35Z
notAfter=2030-01-23 02:48:35Z
sha256 Fingerprint=18:1A:1F:60:06:F9:C0:9E:EA:B9:D8:1A:05:6F:A0:AA:1E:F3:21:E3:FB:40:5C:41:D4:A7:4F:02:38:15:A0:70

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0190031-14-20200120075135
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=146D74F68242DDD0
notBefore=2020-01-20 07:55:23Z
notAfter=2030-09-14 07:55:23Z
sha256 Fingerprint=8E:CA:98:5B:16:89:D1:4C:52:3D:C6:39:99:29:91:66:D6:3E:91:F3:8E:1C:B9:82:C9:CA:94:D1:B4:D2:E8:02

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0190038-14-20230822002724
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=42CDAF1FE1DAE616
notBefore=2023-08-22 00:52:15Z
notAfter=2034-04-16 00:52:15Z
sha256 Fingerprint=CC:C4:4E:88:FB:C0:EF:57:CC:C3:13:36:F6:EE:56:F2:EE:2F:E7:79:1D:B3:55:8F:25:6D:C5:93:08:13:5D:21
```

## 38 certificates affected by shared primes / BatchGCD vulnerability (China)

```subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140020-14-20190904031851
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=3CFE2E49F8C53766
notBefore=2019-09-04 03:25:00Z
notAfter=2030-04-29 03:25:00Z
sha256 Fingerprint=F8:55:48:CF:BC:AA:9D:32:4C:A4:D0:F0:5B:17:30:00:25:7F:2B:FE:36:57:2D:92:E0:E5:BA:71:FD:E4:50:52

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140020-14-20190904031856
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=5E59113C37AE3289
notBefore=2019-09-04 03:25:04Z
notAfter=2030-04-29 03:25:04Z
sha256 Fingerprint=BF:C3:42:40:4A:FB:F5:0A:3C:4E:48:5A:10:D2:95:FC:2B:4E:09:CC:C9:D2:68:69:16:3D:4D:74:F1:B5:82:11

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140020-14-20230709021920
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=5CF050D7EC8F75FC
notBefore=2023-07-09 02:24:55Z
notAfter=2034-03-03 02:24:55Z
sha256 Fingerprint=9F:24:E8:CC:E6:05:CA:4E:E0:E3:46:86:CB:44:B0:C4:61:B5:93:4F:87:33:90:51:16:F8:09:AA:35:DA:A0:10

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140020-14-20230709021921
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=6D1825A7378A7908
notBefore=2023-07-09 02:24:58Z
notAfter=2034-03-03 02:24:58Z
sha256 Fingerprint=16:5B:85:0D:8C:22:64:AD:56:91:56:5C:BB:4F:37:68:67:CB:01:7D:D2:D3:56:28:96:17:F8:48:8E:46:22:1D

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140033-14-20211201140254
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=48ED766772C961EF
notBefore=2021-12-01 08:58:48Z
notAfter=2032-07-26 08:58:48Z
sha256 Fingerprint=4F:BA:67:E7:36:36:59:5D:9A:01:67:EC:52:B4:EE:CD:47:88:23:B2:CF:CF:E1:03:A9:23:82:A9:32:D4:01:81

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140033-14-20211201140255
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=5FEB71D375FC3830
notBefore=2021-12-01 08:58:51Z
notAfter=2032-07-26 08:58:51Z
sha256 Fingerprint=7D:3F:20:51:05:19:7E:D8:28:76:BC:6C:9C:F8:38:72:81:EC:F1:EC:5F:4B:88:13:1C:9F:42:34:4E:39:6C:5E

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140037-14-20170410102536
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=25433A8FB0E616B8
notBefore=2017-04-10 08:44:50Z
notAfter=2027-12-04 08:44:50Z
sha256 Fingerprint=EC:C0:EA:96:C9:D6:61:C9:1B:0A:21:B0:E4:84:FA:70:94:D3:FE:CC:B7:83:77:CA:F2:D1:3E:BD:2B:5B:3E:3C

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140037-14-20170410102539
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=6CE446479F18CC57
notBefore=2017-04-10 08:44:53Z
notAfter=2027-12-04 08:44:53Z
sha256 Fingerprint=7E:D4:BC:8A:D3:DF:2F:10:89:E9:6E:11:7A:43:AB:41:F7:6C:C5:80:E4:62:40:A0:A0:9C:51:BD:01:F0:9D:A3

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140039-14-20180128073748
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=1C973C19CC5E6272
notBefore=2018-01-28 05:52:54Z
notAfter=2028-09-22 05:52:54Z
sha256 Fingerprint=BA:DE:8E:BE:48:B6:D8:7E:68:0C:F1:72:AC:7D:85:4C:A3:BD:97:0E:E3:DD:48:36:8C:22:E9:0D:2B:5A:F5:73

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140039-14-20180128073749
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=2EFE655C38E0E0B5
notBefore=2018-01-28 05:52:53Z
notAfter=2028-09-22 05:52:53Z
sha256 Fingerprint=03:81:22:FA:73:F4:61:35:77:0D:0B:7E:9E:46:23:57:35:EA:49:90:30:52:50:77:1F:EB:6B:C5:01:09:5E:0C

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140054-14-20180417074234
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=5E3FC24D8D1539BA
notBefore=2018-04-17 08:07:03Z
notAfter=2028-12-10 08:07:03Z
sha256 Fingerprint=25:B8:F3:EA:83:1E:5E:48:30:B4:74:D8:22:95:EB:E6:97:01:C8:D4:EB:90:1B:C5:34:1A:37:45:E6:D6:84:DE

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140058-14-20181026112845
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=33E65D11A18B9C5E
notBefore=2018-10-26 11:31:11Z
notAfter=2029-06-20 11:31:11Z
sha256 Fingerprint=FF:D4:FE:2E:C0:45:D2:0F:53:C6:C2:FD:E2:F0:C1:F5:BE:B0:9A:07:2C:E2:3A:32:45:8B:5B:46:B7:2F:CB:E0

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140058-14-20181026112848
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=3F017AD3D9B6A16B
notBefore=2018-10-26 11:31:02Z
notAfter=2029-06-20 11:31:02Z
sha256 Fingerprint=F7:3C:44:43:F0:12:7F:26:F4:22:EE:DF:85:2D:BD:55:17:C9:2B:9F:9D:34:E5:F9:01:0B:CB:EB:00:51:D2:35

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140069-14-20250614091331
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=178D3FCCF9A76715
notBefore=2025-06-13 08:41:11Z
notAfter=2036-02-06 08:41:11Z
sha256 Fingerprint=F6:B6:80:49:2D:6C:E8:61:17:97:B3:DF:09:EE:D3:13:62:8E:4A:AF:A2:01:72:13:FA:57:60:CB:7B:95:E7:F3

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140069-14-20250614091335
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=7CBD9289E56681C4
notBefore=2025-06-13 08:41:16Z
notAfter=2036-02-06 08:41:16Z
sha256 Fingerprint=16:1B:63:5E:31:87:9D:26:C4:8D:E8:80:6B:E0:A8:CC:26:08:67:AC:81:3D:38:EE:12:D9:D5:D5:AF:3B:EA:E7

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140070-14-20190121075552
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=525F768FEF34058A
notBefore=2019-01-21 08:22:58Z
notAfter=2029-09-15 08:22:58Z
sha256 Fingerprint=A7:C1:F1:A5:D2:56:4D:93:80:E1:8D:4A:FB:39:EC:5E:5F:17:3D:C7:7A:B5:5F:B2:3F:BF:A1:72:C5:11:F8:42

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140070-14-20190121075553
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=19D41830C3077A79
notBefore=2019-01-21 08:23:02Z
notAfter=2029-09-15 08:23:02Z
sha256 Fingerprint=7D:13:D6:E5:C6:A8:CD:5E:7C:16:E8:93:05:16:B3:FE:35:BE:C3:74:05:98:F6:BB:32:3C:E8:78:DF:EF:94:00

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140074-14-20180301104122
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=38211A8BD9E0833D
notBefore=2018-03-01 10:15:10Z
notAfter=2028-10-24 10:15:10Z
sha256 Fingerprint=8B:DB:C7:BA:95:F5:AC:EB:03:DD:8A:DC:63:2A:E8:45:A2:75:74:2B:17:DD:C8:12:4B:00:D6:E5:B7:DA:1B:E6

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140074-14-20180301104123
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=567FD32378C08FA2
notBefore=2018-03-01 10:15:05Z
notAfter=2028-10-24 10:15:05Z
sha256 Fingerprint=11:F0:EE:30:13:BE:42:14:A8:80:21:E0:D2:31:F5:F4:FB:90:B8:BD:A9:8E:9D:00:20:8E:CE:53:69:1F:94:38

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140075-14-20240530043929
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=7F694CC39F232029
notBefore=2024-05-30 05:23:09Z
notAfter=2035-01-23 05:23:09Z
sha256 Fingerprint=EE:F4:06:04:DF:C7:A2:94:08:85:C0:D4:6A:F1:23:F8:39:8B:C8:F3:26:F0:22:41:BC:9A:02:B6:B0:95:0E:F7

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140084-14-20180417074232
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=5081F88CA996F29F
notBefore=2018-04-17 08:04:50Z
notAfter=2028-12-10 08:04:50Z
sha256 Fingerprint=E4:4F:D6:CD:F8:0C:F1:82:B3:3A:53:C3:E7:A1:28:53:F4:B1:D3:0F:C3:4A:4E:44:3B:50:1C:2B:4E:83:1D:1C

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0140085-14-20181027025927
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=51CBEAC0CEFF0432
notBefore=2018-10-27 02:57:28Z
notAfter=2029-06-21 02:57:28Z
sha256 Fingerprint=43:7C:7A:EC:D6:CE:96:45:81:82:C5:DE:14:92:E9:1A:5D:87:95:44:E5:59:13:28:DA:74:97:92:0C:16:87:BB

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140086-14-20240530043931
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=657744D3EF9CC699
notBefore=2024-05-30 05:57:23Z
notAfter=2035-01-23 05:57:23Z
sha256 Fingerprint=26:5F:D9:EC:74:71:60:1C:B2:68:59:46:DC:FD:DF:12:DC:BD:A7:C8:54:2A:FF:B5:24:28:84:9C:79:70:CE:0E

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140086-14-20240530104646
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=136857CCCB1BB981
notBefore=2024-05-30 12:04:24Z
notAfter=2035-01-23 12:04:24Z
sha256 Fingerprint=B9:9A:BC:5A:F8:62:9E:E1:4B:F8:83:53:A9:25:0E:21:21:4F:F9:32:11:C3:E4:64:85:7F:E4:49:DD:30:31:61

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140086-14-20240909072353
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=4225284F6AB3EB44
notBefore=2024-09-09 08:29:00Z
notAfter=2035-05-05 08:29:00Z
sha256 Fingerprint=E9:C9:92:57:43:1C:E1:AC:92:21:2F:13:13:D3:FB:C0:1D:55:6D:6E:05:51:2F:D2:69:88:9D:8D:0F:BC:65:96

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140086-14-20240909072354
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=4EFBAE2B778F2AA5
notBefore=2024-09-09 08:29:02Z
notAfter=2035-05-05 08:29:02Z
sha256 Fingerprint=32:09:DA:80:23:37:2E:11:3E:30:A3:F4:36:D6:81:88:BE:DD:CF:69:E7:FD:6F:5F:E1:13:8E:BE:B5:9B:DB:FD

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0140090-14-20240530104645
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=1C8CEA26DD91B7C6
notBefore=2024-05-30 12:15:35Z
notAfter=2035-01-23 12:15:35Z
sha256 Fingerprint=41:71:A7:A5:71:12:2D:A7:B4:8A:C6:5F:04:B2:56:E9:5D:6A:38:A1:4A:76:12:3A:6F:29:22:3D:C4:8E:09:C6

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0170007-14-20190227091705
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=6D208BB76B39A194
notBefore=2019-02-27 08:38:54Z
notAfter=2029-10-22 08:38:54Z
sha256 Fingerprint=7A:6D:F6:35:93:DF:6D:7B:94:2F:C7:C3:9B:87:E7:7F:93:81:9B:09:1B:ED:52:42:16:4D:4D:8A:9B:A7:8C:40

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0170007-14-20190227091714
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=37C9F71BB450CB06
notBefore=2019-02-27 08:38:52Z
notAfter=2029-10-22 08:38:52Z
sha256 Fingerprint=63:F9:2F:F7:CD:22:2B:D2:34:65:9B:18:3D:98:36:50:CA:7D:56:82:98:4B:44:93:CE:75:54:A6:00:9F:22:CB

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0170014-14-20240913231426
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=363EBC21DFB2063A
notBefore=2024-09-13 08:41:12Z
notAfter=2035-05-09 08:41:12Z
sha256 Fingerprint=B6:54:6A:08:C5:B1:1A:45:A1:4D:20:8F:55:53:E8:B8:7C:EC:AF:CD:DC:F6:EE:D8:50:03:3F:8D:3D:76:02:18

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0170014-14-20240913231430
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=3448B76A46D00AC4
notBefore=2024-09-13 08:41:17Z
notAfter=2035-05-09 08:41:17Z
sha256 Fingerprint=4A:F0:4A:6E:50:40:65:E1:7F:86:86:17:67:DE:C2:B8:65:01:C1:90:EE:3D:FF:40:E7:19:E7:F8:F1:9C:AD:4C

subject=C=CN, O=Chinese Government, OU=Ministry of Public Security, OU=Passport, CN=CDS DZHZB0170024-14-20181027025925
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=6AB1B957C315720F
notBefore=2018-10-27 03:09:26Z
notAfter=2029-06-21 03:09:26Z
sha256 Fingerprint=A5:FE:AE:96:28:EA:02:9D:AF:25:71:09:33:FC:DA:58:AD:32:B3:95:97:6B:FE:2C:B7:00:7D:26:C4:C5:26:34

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0190031-14-20240912131143
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=2B85E4B83773FFBE
notBefore=2024-09-12 07:18:32Z
notAfter=2035-05-08 07:18:32Z
sha256 Fingerprint=49:EE:08:FE:0F:E6:DE:95:8C:F5:3B:4C:C4:41:B2:5C:49:F9:83:0A:24:AA:B7:6F:DE:E0:EB:68:E7:CF:4F:EA

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0190031-14-20240912131145
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=6A4E86F7082F1E1E
notBefore=2024-09-12 07:18:38Z
notAfter=2035-05-08 07:18:38Z
sha256 Fingerprint=4D:81:F6:C4:41:6F:A1:DD:10:61:B7:B5:FD:CA:A5:AA:C7:AA:8A:33:38:81:B8:10:81:32:21:1E:AF:4E:BC:30

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0190038-14-20200526070104
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=565B16AFF398235A
notBefore=2020-05-26 06:56:30Z
notAfter=2031-01-19 06:56:30Z
sha256 Fingerprint=12:3C:82:0A:D8:09:F5:9A:64:00:E6:9B:25:DE:85:6A:96:72:0E:43:C5:75:57:D3:EA:76:BF:BF:34:78:07:9F

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0190038-14-20200526070107
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=21BDA1146B299D9B
notBefore=2020-05-26 06:56:28Z
notAfter=2031-01-19 06:56:28Z
sha256 Fingerprint=76:58:F3:73:09:79:2E:D6:4C:4B:76:FF:D1:F5:B6:90:86:1C:B5:8E:1D:EB:33:A3:66:36:88:F2:1F:0B:82:75

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0190038-14-20200731020758
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=3E012F1EB2CE6377
notBefore=2020-07-31 02:19:41Z
notAfter=2031-03-26 02:19:41Z
sha256 Fingerprint=EC:89:BF:9F:A1:95:AC:76:C4:12:5A:17:2B:28:35:71:A6:87:E5:93:64:99:8C:3F:B0:83:13:E6:74:E2:41:45

subject=C=CN, O=Chinese Government, OU=National Immigration Administration of PRC, OU=Passport, CN=CDS DZHZB0190038-14-20200731020759
issuer=C=CN, O=Chinese Government, OU=Ministry of Foreign Affairs, OU=China Passport CA, CN=China Passport Country Signing Certificate
serial=28AA8621733BB6A1
notBefore=2020-07-31 02:19:40Z
notAfter=2031-03-26 02:19:40Z
sha256 Fingerprint=91:07:DA:C0:50:B7:A2:A2:C8:B0:E2:DA:2B:6B:B8:D1:4B:65:AF:45:92:0C:14:BD:F7:31:7C:DF:7F:E2:2A:FD
```

## 1 certificate affected by ROCA (North Korea)

```
subject=CN=CSCA, C=KP
issuer=CN=CSCA, C=KP
serial=60556228
notBefore=2021-03-19 00:00:00Z
notAfter=2036-06-19 00:00:00Z
sha256 Fingerprint=8A:27:95:93:E0:B0:37:CC:EC:89:C7:35:53:36:ED:2A:EC:10:93:E3:40:72:74:35:81:E8:9E:5C:21:FF:19:17
```
