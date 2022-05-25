# - 날씨 데이터를 통한 기온별 옷 추천 챗봇
## - 개요
아래와 같은 사진을 참고하여 카카오톡 오픈빌더를 통해 날씨 데이터를 수집하여<br>
지역별 기온 및 미세먼지와 이를 토대로 기온별 옷 추천해주는 카카오톡 챗봇입니다.

<img src="https://user-images.githubusercontent.com/102271691/170249520-1e02dc87-fe2a-4c02-b35b-adda3add7c44.jpg" width="300" height="450"/>
<img src="https://user-images.githubusercontent.com/102271691/170270301-8c61e146-5b17-413f-97f2-195f6625da94.jpg" width="320" height="450"/>


## - 구성
**개발 환경**
- Server : Ubuntu 18.04 LTS
- IDE : goorm, Visual Studio Code
- Web Framework : flask
- Languages : python
- Service platform : Kakao i Open Builder & Kakao REST_API

**각 소스별 기능**
- KakaoBot.py : flask 웹서버, 카카오톡 챗봇 구현
- Weather.py : 날씨 데이터 크롤링 및 처리, 옷 추천 제공
- searchObject.py : 노래 추천 소스 
- Music_carwling.py : 음악 데이터 크롤링

**파일**
- music_link.txt : 음악 데이터파일
- cityNumber.csv : 지역 번호 csv 파일
- wearing.csv : 기온별 옷 정보

## 📜봇 & 서버 테스트
### 사전 설치 프로그램

    $ git clone https://github.com/myeongsu0923/Weather_fits.git
    $ pip install -r requirements.txt

### 웹 서버 실행
    $ cd Weather_fits
    $ python kakaoBot.py

## 🛠기능 및 작동 화면
### 기능 
- 🌈 지역 별 날씨 정보
- 😷 미세먼지 정보
- 👕 기온별 옷 추천 정보
- 🎶 음악 추천

### 작동 화면
**아래의 링크를 클릭해주세요**
- [날씨정보](https://github.com/myeongsu0923/Weather_fits/wiki/Weather)
- [미세먼지 정보](https://github.com/myeongsu0923/Weather_fits/wiki/Particulate)
- [기온별 옷 추천](https://github.com/myeongsu0923/Weather_fits/wiki/Recommand_Clothes)
- [음악추천](https://github.com/myeongsu0923/Weather_fits/wiki/Recommand_Music)
<br><br> *데모동영상*
[demo](https://plusz47.tistory.com/m/3)