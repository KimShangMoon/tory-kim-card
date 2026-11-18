# 김상문 / Shangmoon Kim (Tory Kim) 전자명함

## 1. 준비된 파일
- index.html: 모바일 전자명함 웹페이지 (한국어/영어 전환)
- contact_ko.vcf: 한국어 연락처 저장
- contact_en.vcf: 영어 연락처 저장
- kakao_qr.png: 제공받은 카카오톡 친구추가 QR을 잘라낸 이미지

## 2. GitHub Pages 무료 게시 방법 (컴퓨터 브라우저 권장)
1. https://github.com 에서 계정을 만들거나 로그인합니다.
2. 오른쪽 위 + > New repository를 누릅니다.
3. Repository name에 tory-kim-card를 입력합니다. (다른 이름도 가능하지만 주소가 바뀝니다.)
4. Public을 선택하고 Create repository를 누릅니다.
5. Add file > Upload files로 이 폴더의 index.html, contact_ko.vcf, contact_en.vcf, kakao_qr.png 4개 파일을 업로드합니다.
   주의: zip 파일 자체를 올리지 말고 4개 파일을 풀어서 업로드해야 합니다.
6. Commit changes를 눌러 저장합니다.
7. 저장소의 Settings > Pages로 이동합니다.
8. Build and deployment > Source는 Deploy from a branch를 선택합니다.
9. Branch에서 main / (root)를 고르고 Save를 누릅니다.
10. 게시 후 표시되는 Visit site 링크로 접속합니다. 주소 형식은 다음과 같습니다.
    https://[깃허브사용자명].github.io/tory-kim-card/
    (이 예시 주소는 실제로 개설한 주소가 아닙니다.)
11. 휴대전화에서 한국어/EN, 연락처 저장, 카카오톡/WhatsApp/Telegram 연결을 직접 눌러 점검합니다.
12. 최종 주소가 정상 작동하면 주소를 기반으로 QR코드를 생성해 종이 명함에 인쇄합니다.

## 3. 명함 인쇄시 주의사항
- 인쇄할 QR에는 이 폴더의 연락처(.vcf)나 파일 이름이 아니라 게시된 홈페이지의 https:// 주소를 넣어야 합니다.
- 가급적 25~30mm 정사각형, 흑백 대비, 둘레 충분한 여백을 유지합니다.
- 다양한 안드로이드/iPhone으로 실제 인쇄 시안을 스캔해 확인합니다.
- QR을 인쇄한 후에는 GitHub 저장소 이름, 사용자명, 도메인, Pages 공개 설정을 변경하거나 사이트를 삭제하지 마세요. 링크가 끊길 수 있습니다.
- 전화/소속 등의 내용을 변경하려면 index.html 및 .vcf를 수정해 기존 저장소에 다시 업로드합니다. 주소는 유지합니다.
- GitHub Pages는 공개 웹사이트입니다. 전화번호, 이메일, 카카오톡 ID 등은 누구나 볼 수 있습니다.

## 4. 카카오톡과 텔레그램 주의사항
- KakaoTalk 버튼은 사용자가 제공한 QR 코드에서 직접 읽어낸 http://qr.kakao.com/talk/... 주소를 사용했습니다. 하지만 웹 버튼으로 열리는 방식은 실제 휴대전화/앱에서 확인해야 합니다.
- 카카오톡 친구추가 QR 보기와 카카오톡 ID(note2905)도 제공하여 예비 방법을 마련했습니다.
- Telegram은 개인정보 설정에서 전화번호로 검색을 허용한 경우에만 전화번호 링크가 작동합니다.
- WhatsApp은 해당 번호가 서비스에 등록된 경우에만 대화로 연결됩니다.

## 5. 명함 문구 제안
한국어: "QR을 스캔하면 연락처 저장 및 메신저 연결이 가능합니다."
영어: "Scan to save my contact or connect via messenger."

공식 안내: https://docs.github.com/en/pages/quickstart
