# SMB-OpenFuck

This tool can be used to upload malicious shortcut files to a writable smb share. If somebody clicks them, they would unknowingly request the attacker (who would be listening with Responder) and deliver their NetNTLMv2 hashes.

### Instructions

```bash
git clone https://github.com/Sayan690/smb-openfuck.git
cd smb-openfuck
python3 smb-openfuck.py [options]
```