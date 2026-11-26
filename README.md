# 모바일 청첩장 사용 가이드

이 문서는 청첩장 디자인과 기능을 사용할 때, 개인정보·관리자 계정·Supabase를 만드는 절차를 정리한 안내서입니다.

## 가장 중요한 원칙

사용자는 반드시 자기 명의의 **GitHub 저장소**, **Supabase 프로젝트**, **관리자 계정**, 그리고 사진 업로드 기능을 사용할 경우 **Google Drive 폴더와 OAuth 앱**을 만들어야 합니다.

기존 운영 청첩장의 Supabase URL, 관리자 계정, 사진, 연락처, 계좌, RSVP, 방명록, Google Drive 폴더는 절대 공유하거나 재사용하지 않습니다.

## 이 템플릿에서 가져갈 것과 새로 준비할 것

| 구분 | 사용 방법 |
| --- | --- |
| 디자인·기능 | HTML, CSS, JavaScript, Supabase Edge Function 코드를 템플릿으로 사용합니다. |
| 청첩장 정보 | 이름, 예식 일시, 장소, 연락처, 계좌, 문구, 사진은 모두 새 정보로 바꿉니다. |
| GitHub | 본인 계정에 새 저장소를 만듭니다. 공개 전까지는 비공개 저장소를 권장합니다. |
| Supabase | 본인 명의의 새 프로젝트를 만들고 URL·publishable key를 사용합니다. |
| 관리자 | 새 Supabase Auth 사용자와 새 관리자 권한을 만듭니다. |
| Google Drive·OAuth | 하객 사진 업로드 기능을 쓸 때만 본인 명의로 새로 만듭니다. |
| 비밀값 | service role key, OAuth client secret, OpenAI API key, password pepper는 코드·Git 기록·메신저에 넣지 않습니다. |

`publishable/anon key`와 Kakao JavaScript key는 브라우저에 노출될 수 있는 값이지만, 반드시 새 프로젝트의 값으로 교체하고 허용 도메인을 제한합니다.

## 시작하기

1. 이 저장소를 본인 GitHub 계정의 새 저장소로 복사합니다.
2. 새 Supabase 프로젝트를 만들고 관리자 이메일·비밀번호를 준비합니다.
3. 청첩장 정보, 사진, 문구, 공유 링크를 본인 정보로 교체합니다.
4. Supabase SQL과 필요한 Edge Function을 설치합니다.
5. 공개 청첩장과 `/admin/`을 모바일에서 충분히 테스트한 뒤 배포합니다.

## 청첩장 정보 바꾸기

다음 파일과 데이터를 새 사용자 정보로 교체합니다.

- `assets/photos/`, `assets/photos.json`, 약도 이미지, OG 이미지와 아이콘
- `index.html`의 이름, 예식 일시, 장소, 주소, 안내 문구
- `config.js`의 `siteKey`, 예식 정보, 공유 문구, Supabase URL·publishable key
- 연락처·계좌·갤러리 시드 SQL의 예시 데이터
- 하객 사진 업로드 SQL의 `site_key`와 Google Drive 폴더 ID
- Kakao 공유 링크와 GitHub Pages 공개 URL

푸시 전에는 실제 사진, 실명, 전화번호, 계좌번호, 주소, Google Drive 폴더 ID, API 키가 남아 있지 않은지 다시 확인합니다.

### `siteKey` 예시값을 모두 바꾸기

템플릿에는 두 청첩장 예시를 위한 `example_wedding`, `example_wedding_second` 값이 남아 있습니다. 새 `siteKey`를 정했다면 저장소 전체에서 이 두 값을 검색해 필요한 곳을 새 값으로 바꿉니다.

- `config.js`의 `siteKey`
- `supabase/sql/wedding_site_settings.sql`의 초기 설정 행
- `supabase/sql/wedding_guest_photos.sql`, `supabase/sql/wedding_guest_photo_uploads.sql`의 사진 업로드 설정 행
- `admin/admin.js`, `admin/index.html`의 RSVP 링크별 필터

청첩장을 하나만 운영한다면 RSVP 필터의 두 번째 예시 버튼은 삭제하거나, 두 예시값을 모두 본인의 `siteKey`로 바꾸지 말고 한 개의 필터만 남기는 편이 좋습니다. 예시값이 남아 있으면 새 RSVP 응답이 관리자 화면에서 `기존 응답`으로 표시될 수 있습니다.

## Supabase 설정

### 1. 프로젝트와 관리자 계정 만들기

1. 본인 Supabase 계정에서 새 프로젝트를 만듭니다.
2. **Authentication → Users**에서 관리자 이메일과 비밀번호를 만듭니다.
3. 프로젝트의 URL과 publishable/anon key를 `config.js`에 입력합니다.
4. SQL Editor에서 아래 기본 SQL을 순서대로 실행합니다.

   1. `guestbook.sql`
   2. `wedding_directory.sql` — 연락처·계좌 예시값을 새 정보로 변경
   3. `admin_portal.sql`
   4. `wedding_gallery_variants.sql`
   5. `wedding_site_settings.sql`
   6. `wedding_gallery_settings.sql`
   7. `wedding_display_settings.sql`
   8. `wedding_rsvp.sql`
   9. `admin_authorize.sql` — 실제 관리자 이메일로 바꾼 뒤 실행

`guestbook_appearance_migration.sql`, `guestbook_drop_legacy_side.sql`, `wedding_accounts_optional_bank_name.sql`, `wedding_rsvp_reset_for_site_tracking.sql`은 기존 데이터를 옮기거나 정리할 때만 쓰는 보조 마이그레이션입니다. 새 빈 프로젝트에는 보통 필요하지 않습니다.

### 2. 사이트 키 정하기

`config.js`의 `siteKey`는 청첩장 데이터를 구분하는 식별자입니다. 예를 들어 `kim_lee_wed`처럼 영문·숫자·하이픈·밑줄로 새 고유 값을 정합니다.

한 Supabase 프로젝트로 여러 청첩장을 운영한다면 청첩장마다 저장소, `siteKey`, 공개 URL, 관리자 권한 범위를 분명히 구분합니다. 처음 사용하는 경우에는 청첩장마다 Supabase 프로젝트를 따로 만드는 편이 가장 안전합니다.

## 관리자 페이지

배포 후 `https://본인계정.github.io/저장소이름/admin/`에서 새 관리자 계정으로 로그인합니다.

관리자 페이지에서는 연락처·계좌·갤러리·참석 여부·표시 옵션을 관리할 수 있습니다. 계좌, RSVP, 방명록 등 방문자 정보가 보이면 RLS 정책과 관리자 권한 SQL이 새 프로젝트에 정상 적용됐는지 먼저 확인합니다.

## 하객 사진 업로드는 선택 기능

사진 업로드 기능을 사용하지 않을 경우 청첩장의 추억 사진 공유 버튼을 관리자 페이지에서 끄고, 아래 Google Drive 설정은 건너뛰어도 됩니다.

사용하려면 다음을 새로 준비합니다.

1. 새 Google Drive 폴더
2. 새 Google Cloud 프로젝트, OAuth 클라이언트, Drive API
3. Supabase SQL을 아래 순서로 실행
   1. `wedding_google_drive_oauth.sql`
   2. `wedding_guest_photos.sql`
   3. `wedding_guest_photo_uploads.sql`
4. Edge Function 배포: `google-drive-authorize`, `google-drive-oauth-callback`, `guest-photo-upload`
5. Edge Function Secrets
   - `GOOGLE_DRIVE_CLIENT_ID`
   - `GOOGLE_DRIVE_CLIENT_SECRET`
   - `SITE_ORIGIN` — 새 공개 청첩장 주소

Google OAuth redirect URI는 반드시 **새 Supabase 프로젝트의 callback 주소**를 사용합니다. 다른 청첩장의 Google Drive 폴더, OAuth 앱, Secret은 공유하지 않습니다.

사진 업로드 관련 SQL 안의 `example_wedding`과 `REPLACE_WITH_GOOGLE_DRIVE_FOLDER_ID`도 실제 `siteKey`와 새 Google Drive 폴더 ID로 바꾼 뒤 실행합니다.

## GitHub Pages 배포와 모바일 캐시

새 저장소의 `main` 브랜치를 GitHub Pages 배포 원본으로 설정하고, `config.js`의 공유 링크도 새 공개 URL로 바꿉니다.

HTML, CSS, JavaScript를 수정해 배포할 때는 `version.json`의 버전과 각 페이지의 `version-check.js?v=...` 버전을 함께 올립니다. 그래야 이미 링크를 열어 둔 모바일 브라우저도 새 버전을 감지해 다시 불러옵니다.

## 최종 점검표

- [ ] 모든 이름, 날짜, 장소, 연락처, 계좌, 사진, 문구가 새 정보다.
- [ ] `config.js`에 새 Supabase URL·publishable key·`siteKey`가 입력돼 있다.
- [ ] 다른 청첩장의 Supabase, Storage, 관리자, Google Drive, OAuth 앱을 사용하지 않는다.
- [ ] service role key, OAuth secret, OpenAI API key, password pepper가 Git 기록·코드·메신저에 없다.
- [ ] 새 관리자 계정만 새 `/admin/`에 로그인할 수 있다.
- [ ] GitHub Pages 공개 URL, Kakao 공유 링크, OG 이미지를 확인했다.
- [ ] 모바일에서 청첩장, 관리자, RSVP, 방명록, 사진 업로드 기능(사용 시)을 테스트했다.
