# Go starter for SakooCloud

پروژهٔ نمونهٔ آماده برای استقرار **Go** روی [سکو کلود](https://sakoocloud.ir). این مخزن کوچک‌ترین پروژهٔ قابل‌اجرا را دارد تا مسیر ساخت و استقرار را در چند دقیقه امتحان کنید و بعد کد خودتان را جایگزین کنید.

| | |
| --- | --- |
| رانتایم | `go` |
| پورت | `8080` |
| راهنما | [Go در مستندات سکو کلود](https://docs.sakoocloud.ir/paas/go) |

## اجرای محلی

```sh
go run .
```

## استقرار با CLI

```sh
npm install -g @sakoocloud/cli
sakoo login
sakoo projects list
sakoo apps create --project YOUR_PROJECT_ID --name go-starter --runtime go --port 8080
sakoo link --app YOUR_APP_ID
sakoo deploy
```

شناسهٔ پروژه را از `sakoo projects list` و شناسهٔ اپلیکیشن را از خروجی `sakoo apps create` بردارید.
پس از استقرار، مسیر `/healthz` باید پاسخ HTTP 200 برگرداند.

## استقرار از GitHub

این مخزن را fork کنید. در [کنسول سکو کلود](https://console.sakoocloud.ir) اپلیکیشن را با رانتایم `go` و پورت `8080` بسازید، مخزن را وصل کنید و مسیر پروژه را خالی بگذارید. هر push روی شاخهٔ انتخاب‌شده دوباره مستقر می‌شود.

## لینک‌ها

- [مستندات سکو کلود](https://docs.sakoocloud.ir)
- [مرجع CLI](https://docs.sakoocloud.ir/cli/reference)
- [همهٔ پروژه‌های نمونه](https://github.com/sakoocloud)

مجوز: MIT
