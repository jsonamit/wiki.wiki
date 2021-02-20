**Steps 1 - **

**npm install crypto-js --save**
**npm install @types/crypto-js –save**

**Steps 2 - Add the script path in “angular.json” file.**

### "scripts": [
###               "../node_modules/crypto-js/crypto-js.js"
###             ]

**Steps 3 - **

### import { Injectable } from '@angular/core';
### import * as CryptoJS from 'crypto-js';

### @Injectable({
###   providedIn: 'root'
### })

### export class EncrDecrService {
###   keys: string = '123456$#@$^@1ERF';

###   constructor() { }

###   encrypt(value) {
###     var key = CryptoJS.enc.Utf8.parse(this.keys);
###     var iv = CryptoJS.enc.Utf8.parse(this.keys);
###     var encrypted = CryptoJS.AES.encrypt(CryptoJS.enc.Utf8.parse(value.toString()), key,
###       {
###         keySize: 128 / 8,
###         iv: iv,
###         mode: CryptoJS.mode.CBC,
###         padding: CryptoJS.pad.Pkcs7
###       });

###     return encrypted.toString().trim().replace('/', '@@@').replace('/', '@@@').replace('/', '@@@').replace('/', '@@@').replace('/', '@@@');
###   }

  ### decrypt(value) {
###     value = value.replace('@@@', '/').replace('@@@', '/').replace('@@@', '/').replace('@@@', '/').replace('@@@', '/');
###     var key = CryptoJS.enc.Utf8.parse(this.keys);
###     var iv = CryptoJS.enc.Utf8.parse(this.keys);
###     var decrypted = CryptoJS.AES.decrypt(value, key, {
###       keySize: 128 / 8,
###       iv: iv,
###       mode: CryptoJS.mode.CBC,
###       padding: CryptoJS.pad.Pkcs7
###     });

###     return decrypted.toString(CryptoJS.enc.Utf8).trim();
###   }
### }

