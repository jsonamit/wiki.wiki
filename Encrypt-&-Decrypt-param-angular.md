**Encrypt & Decrypt param using angular**

`import { Injectable } from '@angular/core';`
`import * as CryptoJS from 'crypto-js';`

`@Injectable({`
  `providedIn: 'root'`
`})`

`export class EncrDecrService {`
  `keys: string = '123456$#@$^@1ERF';`

  `constructor() { }`

  `//The set method is use for encrypt the value.`
  `encrypt(value) {`
    `var key = CryptoJS.enc.Utf8.parse(this.keys);`
    `var iv = CryptoJS.enc.Utf8.parse(this.keys);`
    `var encrypted = CryptoJS.AES.encrypt(CryptoJS.enc.Utf8.parse(value.toString()), key,`
      `{`
        `keySize: 128 / 8,`
        `iv: iv,`
        `mode: CryptoJS.mode.CBC,`
        `padding: CryptoJS.pad.Pkcs7`
      `});`

    `return encrypted.toString().trim().replace('/', '@@@').replace('/', '@@@').replace('/', '@@@').replace('/', '@@@').replace('/', '@@@');`
  `}`

  `//The get method is use for decrypt the value.`
  `decrypt(value) {`
    `value = value.replace('@@@', '/').replace('@@@', '/').replace('@@@', '/').replace('@@@', '/').replace('@@@', '/');`
    `var key = CryptoJS.enc.Utf8.parse(this.keys);`
    `var iv = CryptoJS.enc.Utf8.parse(this.keys);`
    `var decrypted = CryptoJS.AES.decrypt(value, key, {`
      `keySize: 128 / 8,`
      `iv: iv,`
      `mode: CryptoJS.mode.CBC,`
      `padding: CryptoJS.pad.Pkcs7`
    `});`

    `return decrypted.toString(CryptoJS.enc.Utf8).trim();`
  `}`
`}`

