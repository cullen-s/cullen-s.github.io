---
title: "Random Numbers"
last_modified_at: 2022-01-11T16:20:02-05:00
excerpt: A great password you'll probably write down on a sticky note anyways.
header:
  overlay_image: /assets/images/pwdgenheader.png
  overlay_filter: 0.5
categories:
  - Blog
tags:
  - web
  - security
  - ui/ux
---

Making the random truly random is easier thanks to the Web Crypto API. No, it does not solve the human element, but it does solve the problem of slow and vulnerable to side-channel attacks pure-JS libraries of the past. This low-level API has been widely adopted by browsers since around 2015 and has received notable improvements in the early 2020's. A new Web Cryptography API Level 2 is expected in the future. It's good for generating a cryptographic salt, hex token, or a password in this example case. 

## Why is it actually safe?

It moves cryptographic operations out of the predictable JS engine's math formulas *(looking at you, Math.random())* and instead taps into your browser's native libraries to reach OS-level entropy. As deterministic as computers try to be, there's just enough chaos at the kernel level to fill an entropy pool. The OS uses that pool to seed its CSPRNG (Cryptographically Secure Pseudorandom Number Generator) -- which is exposed differently on every OS. That's what turns raw hardware noise into a stream of unpredictable numbers. The Web Crypto API bridges the gap between a sandboxed web page and that OS kernel. Super resilient and isolated. Developers just need to make sure the random seed is truly random.

## Password Generator

You can give it a shot yourself at [cullen-s.github.io/getapassword/](https://cullen-s.github.io/getapassword/)

In this use case, getSecureRandomInt() is generating a random integer between 0 and max-1 using the API to ensure randomness, alongside some rejection sampling to ensure no characters appear more often than others. After the array is filled, the Fisher-Yates shuffle scrambles the positions in the array to make sure characters aren't always placed in a predictable order at the beginning of the password. 
