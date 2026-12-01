# 지윤님의 비서실

잠금 상태로 배포되는 개인 대시보드입니다.

- 내용은 **AES-256-GCM** 으로 암호화되어 있고, 열쇠는 **PBKDF2-HMAC-SHA256(150,000회)** 으로 비밀번호에서 파생됩니다.
- 이 저장소의 파일에는 **암호문만** 들어 있습니다. 평문 비밀번호·일정·예산·개인정보는 없습니다.
- GitHub Pages: <https://jiyun-dongsik.github.io/>

빌드와 배포는 비공개 작업 폴더(`projects/office-pages/`)에서 아래 순서로 합니다.

```bash
python3 src/build.py --password '<비밀번호>'   # 재암호화
./deploy.sh                                   # 푸시
```
