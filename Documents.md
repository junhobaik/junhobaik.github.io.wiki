- [Basic Setting](#basic-setting)
- [Markdown YAML Front matter](#markdown-yaml-front-matter)
- [Deploy](#deploy)
- [Customize](#customize)

## Basic Setting

### Create `.env`

Algolia Search를 사용하기 위함으로 Algolia에 가입하여 키 발급이 필요합니다.

```
ALGOLIA_APP_ID=ABCDE
ALGOLIA_SEARCH_ONLY_API_KEY=ABCDE
ALGOLIA_ADMIN_API_KEY=ABCDE
ALGOLIA_INDEX_NAME=ABCDE
```

### Modify `config.js`

root 경로에 위치한 config.js를 본인의 정보에 맞춰 수정해주세요, 모든 값은 필수 값입니다.

```javascript
module.exports = {
  title: `HUNDRED`, // 사이트의 제목
  author: 'Junho Baik', // 사이트의 소유자
  description: "Junho Baik's blog", // 사이트의 설명
  siteUrl: 'https://junhobaik.github.io', // 사이트의 주소

  // header config
  titleLogo: () => {
    return require('./src/images/profile.png') // 로고 이미지의 경로
  },
  titleLogoShow: true, // 타이틀 로고의 출력 유무, boolean, default=false
  bio: 'Hello World!', // 타이틀 제목 아래의 부제목
  bioShow: true, // 부제목의 출력 유무, boolean, default=true

  // addtional
  googleAnalyticsTrackingId: 'UA-111111111-1', // 구글 애널리틱스 추적ID
}
```

## Markdown YAML Front matter

```
---
title: title here...
date: 2018-01-01
tags:
  - javascript
  - ES6
keywords:
  - keyword1
  - keyword2
published: true
---

contents here...
```

| Variable | Description                              |
|----------|------------------------------------------|
| `title`  | **(필수값)** 해당 포스트의 제목을 입력   |
| `date`   | **(필수값)** 해당 포스트의 작성일을 입력 |
| `tags `  | **(선택)** 게시물의 태그(#)를 입력 |
| `keywords `  | **(선택)** SEO meta keywords에 해당하는 것으로 검색엔진의 검색 결과에 추가 반영 |
| `published` | **(선택)** `default=ture` 배포 시 포스트 노출 여부를 결정 |

\+ 모든 값은 `''`, `""`로 감싸지 않습니다.

```
# date Examples

## Case 1
date: 2018-09-01

## Case 2
date: 2018-09-01 22:00:00

## 'Time zone' Not Support
## There is no error but ignores the time zone
date: 2018-09-01 20:00:00 +0900
```


```
# tags & keywords Examples

## Case 1
tags: onlyOneTag

## Case 2
tags: [tag1, tag2]

## Case 3
tags:
  - tag1
  - tag2
```

## Deploy

`npm run deploy`

gh-pages 모듈을 통해 배포됩니다.

지금 작업하는 브랜치는 gatsby-dev 브랜치이며 master 브랜치에서는 작업하지 않습니다.

master 브랜치는 빌드된 파일이 gh-pages를 통해 배포되는 브랜치로 쓰입니다.

## Customize

### Modify `./src/utils/vatiavles.scss`

테마와 전반적인 스타일을 수정할 수 있습니다.

`$theme` 값을 수정하여 색 테마를 변경할 수 있습니다.

#### Theme list

- basic
- whiteTheme

```scss
/** theme (default: basic) */
$theme: whiteTheme;
/////////////////////////////

$break-small: 50em;
$break-medium: 70em;

// ...

```



### Modify `./src/utils/typography.js`

구글 폰트를 이용할 수 있습니다.

```javascript
//...

const googleFont = [
  {
    name: 'Nanum Gothic Coding' // google font 이름은 필수 값입니다.
  },
  {
    name: 'Nanum Gothic',
    bold: [400, 700] // 필요 시 blod값을 입력 할 수 있습니다.
  }
]

const typography = new Typography({
  baseFontSize: '16px',
  baseLineHeight: 1.666,
  headerFontFamily: [
    'Nanum Gothic'
  ],
  bodyFontFamily: ['Nanum Gothic Coding'],
})

//...
```