# GITHUB LAB GUIDE (BEGINNER → INTERMEDIATE)

### Objective
Learn how to:
- Create a GitHub account
- Set up Git on your computer
- Use SSH authentication
- Clone, commit, and push code to GitHub

## STEP 1: Install Git (if not installed)
Check:
```
git --version
```
If not installed:
Go to https://git-scm.com/downloads

<img width="546" height="58" alt="image" src="https://github.com/user-attachments/assets/4963f7bf-4f45-4042-815a-80e4e86304f1" />

## STEP 2: Set Up SSH (What you already did)
Generate SSH key:
```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
Start SSH agent:
```
Set-Service ssh-agent -StartupType Automatic
Start-Service ssh-agent
```
Add key:
```
ssh-add $env:USERPROFILE\.ssh\id_rsa
```

<img width="1106" height="548" alt="image" src="https://github.com/user-attachments/assets/3e8dea81-fcb6-43ae-a930-026a261e11fe" />

<img width="1266" height="552" alt="image" src="https://github.com/user-attachments/assets/ec6c5c5d-3bb8-4cb1-a42c-5263e52068b2" />

## STEP 3: Add SSH Key to GitHub
1. Copy key:
```
type $env:USERPROFILE\.ssh\id_rsa.pub
```
Go to:
```
👉 https://github.com/settings/keys
```
Click:
- New SSH Key
- Paste key
- Save

<img width="1610" height="638" alt="Screenshot 2026-05-24 004152" src="https://github.com/user-attachments/assets/2444594f-8c8d-4e33-bfca-208399b0dd28" />

<img width="2164" height="865" alt="Screenshot 2026-05-24 004002" src="https://github.com/user-attachments/assets/944152b6-732d-41be-986e-201cc7661e13" />

<img width="521" height="883" alt="Screenshot 2026-05-24 003947" src="https://github.com/user-attachments/assets/d8ab0e67-4440-4faa-8d94-284e53740b3d" />

## STEP 4: Test Connection
```
ssh -T git@github.com
```
Success output:
```
Hi username! You've successfully authenticated...
```

## Conclusion
You have successfully:
- Generated SSH keys
- Started and configured SSH Agent
- Added your SSH key to GitHub
- Verified secure SSH authentication

### You can now securely connect to GitHub without repeatedly entering your password.
