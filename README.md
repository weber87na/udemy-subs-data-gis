# Udemy 繁中字幕：資料庫／SQL／GIS 地圖

本repo保存課程的繁中／英文固定雙語字幕資料，外掛：[udemy-translater2](https://github.com/weber87na/udemy-translater2)。

在外掛「字幕管理」加入 `weber87na/udemy-subs-data-gis`，選課下載；或下載下列單門課字幕包ZIP後匯入。VTT另在對應Release提供，不需要下載整個repo。

| 課程 | 影片 | 字幕句組 | 安裝 |
|---|---:|---:|---|
| [Introduction to GDAL](courses/726912/) | 8 | 897 | [字幕包](https://github.com/weber87na/udemy-subs-data-gis/releases/download/course-726912-v1.0.0/course-726912-zh-Hant-v1.0.0.zip) |
| [Oracle SQL Developer: Mastering its Features + Tips & Tricks](courses/609956/) | 43 | 1555 | [字幕包](https://github.com/weber87na/udemy-subs-data-gis/releases/download/course-609956-v1.0.0/course-609956-zh-Hant-v1.0.0.zip) |
| [Learning the Open Source GIS Stack: Web Mapping w/ Geoserver](courses/2659034/) | 22 | 2224 | [字幕包](https://github.com/weber87na/udemy-subs-data-gis/releases/download/course-2659034-v1.0.0/course-2659034-zh-Hant-v1.0.0.zip) |
| [Manage spatial data with Microsoft SQL  Server](courses/1283224/) | 22 | 2348 | [字幕包](https://github.com/weber87na/udemy-subs-data-gis/releases/download/course-1283224-v1.0.0/course-1283224-zh-Hant-v1.0.0.zip) |
| [SQL Server Performance Tuning Part 1](courses/1343814/) | 37 | 4347 | [字幕包](https://github.com/weber87na/udemy-subs-data-gis/releases/download/course-1343814-v1.0.0/course-1343814-zh-Hant-v1.0.0.zip) |
| [SQL Server Performance Tuning Part 2](courses/1446866/) | 41 | 5984 | [字幕包](https://github.com/weber87na/udemy-subs-data-gis/releases/download/course-1446866-v1.0.0/course-1446866-zh-Hant-v1.0.0.zip) |

來源JSON位於courses/<courseId>/lectures，course.json記錄各檔SHA256與全課完整性。ZIP是Releases資產，不納入Git。

## 驗證與更新

需要Node.js 18以上，沒有額外相依套件。驗證：`node tools/verify.mjs`。翻譯保留原課程敘述與版本；若有校譯註記，位於該課review檔。

1. 修改對應courses/<courseId>/lectures中的JSON，保留課程與講座ID、sourceHash與時間軸；目錄變動時同步調整course.json的lectures。
2. 提升courses/<courseId>/course.json的version（例如1.0.0改為1.0.1）。已發佈版本不可替換內容。
3. 執行 `node tools/package-course.mjs --course <courseId> --out artifacts`。工具會重算各檔hash與全課數量、更新course.json、catalog.json與本目錄，並產生單課runtime/VTT兩個ZIP及release JSON。
4. 再執行 `node tools/verify.mjs`，提交來源JSON與更新後的目錄。將artifacts中的兩個ZIP附加到release JSON指定tag的GitHub Release；ZIP不要提交Git。
