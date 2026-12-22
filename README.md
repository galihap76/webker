<img width="2416" height="1236" alt="carbon (2)" src="https://github.com/user-attachments/assets/6b41384a-f050-439d-a7b2-5299499ec67a" />

<hr/>

![version-1.0.0](https://img.shields.io/badge/version-1.0.0-green)
[![MIT](https://img.shields.io/badge/license-MIT-blue)](https://img.shields.io/badge/license-MIT-blue)
[![Python3](https://img.shields.io/badge/language-Python3-red)](https://img.shields.io/badge/language-Python3-red)

## Why I Built WebKer

WebKer is short for **Web Kerang**, an Indonesian wordplay that translates to Web Shell in English. WebKer was created as an open-source project to provide a simple tool for web security testing and experimentation.

The idea behind this project came from my interest in web security, particularly Remote Code Execution (RCE) vulnerabilities. When I encounter a potential RCE vulnerability during an authorized security assessment, I want to have a lightweight tool that can help me validate and investigate it.

This project is also a way for me to learn, experiment, and share what I build with the developer and cybersecurity community.

WebKer is still a work in progress, and contributions, suggestions, and feedback are welcome.

**Disclaimer:** WebKer is intended for educational purposes and authorized security testing only. Do not use it against systems without permission.

## Features

- Do RCE via CLI (Python)
- Insert web shell payload via image (steganografi)
- Analyze metadata image

## Install

```
1. git clone https://github.com/galihap76/webker.git

2. cd webker

3. pip install -r requirements.txt

4. python webker.py -h
```

## Usage

Do RCE via CLI

```
python3 webker.py -u <URL> -p <parameter> -m <METHOD> --cookie=<COOKIE> (cookie is opsional)
```

Analyze Image 

```
python3 webker.py -a <IMAGE>
```

Steganografi And Insert Payload

```
python3 webker.py -s <IMAGE> --payload <YOUR PAYLOAD>
```

## Upcoming Features

- POST method support
- Improving Web Shell

<hr/>

Updates will come whenever I have time to work on this project.
