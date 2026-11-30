# FIRE-TAG 대시보드

## 내 PC에서 실행

Git과 Python 3가 설치된 PC의 터미널에서 실행하세요.

```sh
git clone https://github.com/Juuuuuuuh/Fire-Dashboard.git
cd Fire-Dashboard
python3 -m http.server 3000 --bind 127.0.0.1
```

Windows에서 `python3` 명령이 없으면 마지막 줄을 아래 명령으로 실행하세요.

```powershell
py -3 -m http.server 3000 --bind 127.0.0.1
```

터미널을 켜 둔 채 브라우저에서 아래 주소를 열면 가상 훈련 화면이 시작됩니다. 종료하려면 터미널에서 `Ctrl+C`를 누르세요. [http://localhost:3000](http://localhost:3000)

이미 레포를 내려받았다면 `Fire-Dashboard` 폴더에서 `git pull --ff-only`로 갱신한 뒤 서버 명령을 실행하세요.

## 실측 장비 연결

`index_full.html`은 FIRE-TAG 서버의 `/api/state` 데이터를 받아 실측 위치를 표시합니다. 위 주소에서는 가상 훈련 데이터를 사용합니다.
