* https://www.wibu.com/wibukey.html
* [Vellum Solids 99 & WIBU-KEY - Tutorial by CrackZ](http://woodmann.com/crackz/Tutorials/Vellwibu.htm)

* http://support.wibu.de/en/faq/faq.html
* http://support.wibu.de/en/faq/local.html
* http://support.wibu.de/en/faq/autoenc.html

# `wku`

检测加密狗设备（可获取FIRM_CODE）

```
wku64 list
```

加密狗版本

```
wku64 version
```

快速验证加密狗是否可正常使用

```
wku64 test
```

# 现象及错误码

## 单进程单线程

| 现象 | API: 错误码 |
| --- | ---    |
| 正确加密狗 | 正常使用 |
| 没有加密狗 | `WkbOpen2`: `WKB_ERROR_ENTRY_NOT_FOUND` |
| 没有加密狗 | `WkbCrypt2`: `WKB_ERROR_SERIAL_NOT_FOUND` |
| 错误公司码 | `WkbOpen2`: `WKB_ERROR_ENTRY_NOT_FOUND` |
| 错误产品码 | `WkbOpen2`: `WKB_ERROR_ENTRY_NOT_FOUND` |
| 许可证过期 | `WkbCrypt2`: `WKB_ERROR_OUT_OF_DATE` |
| 次数限制 | `WkbCrypt2`: `WKB_ERROR_BOXLIMIT_IS_ZERO` |

## 单进程多线程

| 现象 | API: 错误码 |
| --- | ---    |
| 没有加密狗 | `WkbOpen2`: `WKB_ERROR_ENTRY_NOT_FOUND` |
| 错误公司码 |  |
| 错误产品码 |  |
| 许可证过期 |  |
| 次数限制 | `WkbCrypt2`: `WKB_ERROR_INVALID_HANDLE` |

## 多进程

| 现象 | API: 错误码 |
| --- | ---    |
| 正确加密狗 | 正常使用 |
| 没有加密狗 | `WkbOpen2`: `WKB_ERROR_ENTRY_NOT_FOUND` |
| 错误公司码 | `WkbOpen2`: `WKB_ERROR_ENTRY_NOT_FOUND` |
| 错误公司码 | `WkbOpen2`: `ERROR_NOT_DEFINED:17` |
| 错误产品码 | `WkbOpen2`: `WKB_ERROR_ENTRY_NOT_FOUND` |
| 错误产品码 | `WkbOpen2`: `ERROR_NOT_DEFINED:17` |
| 许可证过期 | `WkbCrypt2`: `WKB_ERROR_OUT_OF_DATE` |
| 次数限制 | `WkbCrypt2`: `WKB_ERROR_BOXLIMIT_IS_ZERO` |