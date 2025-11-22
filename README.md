# Scripted-Attacks

## Description
Simulated botnet with AI evasion and ZKP anonymity for ethical hacking research. Full pipeline: recon (nmap), attack (SYN flood), exfil (fake data), cleanup. Kali C&C commands Windows 7 bot.

**Goal:** AI automation (80%+ model accuracy), ZKP proofs without disclosure.

**Disclaimer:** Educational only. No real harm.

## Features
- AI Evasion: Scikit-Learn RandomForest adapts to defenses.
- ZKP Anonymity: PyCryptodome DSA proves tasks anonymously.
- Scripted Attacks: SYN flood, exfil.
- Cross-VM: Host-Only network.
- Persistence: Bot reconnects.

## Requirements
- VMs: Kali (192.168.56.102), Windows 7 (192.168.56.1).
- Python 3.7+: numpy, scikit-learn, pycryptodome.
- Networking: VirtualBox Host-Only.

## Installation
1. Install deps: `pip3 install numpy scikit-learn pycryptodome` (Kali), `pip install numpy scikit-learn pycryptodome` (Windows).
2. Clone: `git clone git@github.com:Brissupper/Scripted-Attacks.git`.

## Usage
1. Windows: `python bot_client.py` (connects to C&C).
2. Kali: `python3 botnet_sim.py` (commands SYN_FLOOD, EXFIL).
3. Monitor: Windows for attacks, Kali for exfil/proofs.

## Output Example

Model Accuracy: 85.00%
Bot connected
Launching SYN_FLOOD (evasion: 0.92)
EXFIL: Stolen data
PROOF: hex_signature
Proofs verified anonymously


## Mindset
"AI hacks AI"—evade with ML, prove with ZKP.

## Author
Brissupper

## License
Educational only.
