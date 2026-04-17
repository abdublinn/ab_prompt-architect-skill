# Prompt Architect Skill

Claude skill for professional-grade prompt engineering. Implements a 5-step pipeline with framework selection, scoring rubric, model-specific optimization, and anti-pattern reference.

## Contents (after decryption)

```
prompt-architect.skill  (zip archive)
├── SKILL.md                     — main pipeline (5 steps)
└── references/
    ├── templates.md             — 8 templates: LangGPT, CO-STAR, CRISPE, RISEN, TIDD-EC, AutoGPT...
    ├── methods.md               — 8 prompting methods (CoT, Few-shot, Role, etc.)
    ├── agent-patterns.md        — 4 agent design patterns + ReAct, Reflexion, LATS
    └── antipatterns.md          — 10 anti-patterns with before/after examples + review checklist
```

## How to decrypt

The file `prompt-architect.skill.enc` is encrypted with AES-256-CBC.  
Contact the author to receive the password.

### PowerShell (Windows)

```powershell
$src   = "prompt-architect.skill.enc"
$dst   = "prompt-architect.skill"
$pass  = "YOUR_PASSWORD_HERE"

$bytes = [System.IO.File]::ReadAllBytes($src)
$salt  = $bytes[0..15]
$iv    = $bytes[16..31]
$data  = $bytes[32..($bytes.Length - 1)]

$aes          = [System.Security.Cryptography.Aes]::Create()
$aes.KeySize  = 256; $aes.BlockSize = 128; $aes.Mode = 'CBC'; $aes.IV = $iv
$key          = New-Object System.Security.Cryptography.Rfc2898DeriveBytes($pass, $salt, 100000)
$aes.Key      = $key.GetBytes(32)

$dec      = $aes.CreateDecryptor()
$decBytes = $dec.TransformFinalBlock($data, 0, $data.Length)
[System.IO.File]::WriteAllBytes($dst, $decBytes)
Write-Host "Decrypted → $dst"
```

### Python 3

```python
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
from cryptography.hazmat.primitives import hashes
import base64, os

with open("prompt-architect.skill.enc", "rb") as f:
    raw = f.read()

salt, iv, data = raw[:16], raw[16:32], raw[32:]
password = b"YOUR_PASSWORD_HERE"

kdf = PBKDF2HMAC(algorithm=hashes.SHA1(), length=32, salt=salt, iterations=100000)
key = kdf.derive(password)

cipher = Cipher(algorithms.AES(key), modes.CBC(iv))
dec = cipher.decryptor()
result = dec.update(data) + dec.finalize()

# remove PKCS7 padding
pad = result[-1]
result = result[:-pad]

with open("prompt-architect.skill", "wb") as f:
    f.write(result)
print("Decrypted → prompt-architect.skill")
```

## How to install the skill

1. Decrypt the file to get `prompt-architect.skill`
2. In Claude Code: open Settings → Skills → Add skill → select the file
3. Trigger phrases: `промпт`, `prompt`, `system prompt`, `CoT`, `создай агента`, `prompt engineering`
