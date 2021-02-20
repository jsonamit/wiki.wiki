**Encrypt & Decrypt param using angular**

_import { Injectable } from '@angular/core';_
_import * as CryptoJS from 'crypto-js';_

_@Injectable({_
  _providedIn: 'root'_
_})_

_export class EncrDecrService {_
  _keys: string = '123456$#@$^@1ERF';_

  _constructor() { }_

  _//The set method is use for encrypt the value._
  _encrypt(value) {_
    _var key = CryptoJS.enc.Utf8.parse(this.keys);_
    _var iv = CryptoJS.enc.Utf8.parse(this.keys);_
    _var encrypted = CryptoJS.AES.encrypt(CryptoJS.enc.Utf8.parse(value.toString()), key,_
      _{_
        _keySize: 128 / 8,_
        _iv: iv,_
        _mode: CryptoJS.mode.CBC,_
        _padding: CryptoJS.pad.Pkcs7_
      _});_

    _return encrypted.toString().trim().replace('/', '@@@').replace('/', '@@@').replace('/', '@@@').replace('/', '@@@').replace('/', '@@@');_
  _}_

  _//The get method is use for decrypt the value._
  _decrypt(value) {_
    _value = value.replace('@@@', '/').replace('@@@', '/').replace('@@@', '/').replace('@@@', '/').replace('@@@', '/');_
    _var key = CryptoJS.enc.Utf8.parse(this.keys);_
    _var iv = CryptoJS.enc.Utf8.parse(this.keys);_
    _var decrypted = CryptoJS.AES.decrypt(value, key, {_
      _keySize: 128 / 8,_
      _iv: iv,_
      _mode: CryptoJS.mode.CBC,_
      _padding: CryptoJS.pad.Pkcs7_
    _});_

    _return decrypted.toString(CryptoJS.enc.Utf8).trim();_
  _}_
_}_

