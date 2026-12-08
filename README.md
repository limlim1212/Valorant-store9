# Valorant-store9

발로란트 스킨·상점 안드로이드 앱(`com.snowflake.valoshop`)의 **업데이트 배포 저장소**입니다.
소스 코드는 올리지 않고, 앱이 스스로 새 버전을 확인할 때 쓰는 파일 두 개만 둡니다.

| 파일 | 주소 |
|---|---|
| 매니페스트 | `https://raw.githubusercontent.com/limlim1212/Valorant-store9/main/version.json` |
| APK | `https://github.com/limlim1212/Valorant-store9/releases/download/v1.7/valorant-skin-shop.apk` |

```json
{
 "versionCode": 8,
 "versionName": "1.7",
 "url": "…/releases/download/v1.7/valorant-skin-shop.apk",
 "notes": "…",
 "sha256": "…",
 "size": 279737
}
```

앱은 실행할 때 `version.json`을 확인하고, `versionCode`가 더 크면 배너를 띄워
APK를 내려받은 뒤 `sha256`과 크기를 검증하고 설치 창을 엽니다.
APK 주소는 태그가 박힌 Release 에셋이라, 매니페스트가 캐시되어도 항상 같은 바이트를 받습니다.

This is a public release channel for a personal Android app. Only the signed APK and
its version manifest are published here; no source code, credentials, or cookies.
