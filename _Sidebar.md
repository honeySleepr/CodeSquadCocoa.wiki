# [ㄹ](https://github.com/honeySleepr/CodeSquadCocoa/wiki/Codesquad-Cocoa-%ED%9A%8C%EA%B3%A0)
## 32
ㅁㅈ디;ㅏ럳ㅈ미라ㅓㄷㅈ
ㅁㄷㅈㄹㅈㄷㅁ리ㅏㅓㅗㅁㅈㄷㄹ
# TIL
## `tee` 명령어
* `echo "AAAAAA" > /etc/nginx/conf.d/service-url.inc`

> service-url.inc 파일의 내용을 “AAAAA” 로 덮어씌우려 했으나 Permission Denied 되었다.

1. `sudo echo "AAAAAA" > /etc/nginx/conf.d/service-url.inc`, 
`echo "AAAAAA" > sudo /etc/nginx/conf.d/service-url.inc` 등은 당연히 제대로 동작하지 않았다.

2. 출력 내용을 파일에 넣는 tee 명령을 이용하여 해결하였다
`echo "AAAAAA" | sudo tee /etc/nginx/conf.d/service-url.inc`


## Forward Proxy, Reverse Proxy

> 사용자로부터 오는 요청을 처리해주는게 Forward Proxy,
> 그 요청들을 각 server로 뿌려주는게 Reverse Proxy 인 듯 하다.


[image:D197D53C-1943-425C-B793-2B1E17EE6C37-23864-0000063A55955BC3/54BBDFFC-4121-454E-8BBD-B3FE905FDA65.png]
[image:1E37F994-3F07-408C-BD21-DD9768C0C023-23864-0000063A6263A4F8/494D635A-31EC-44C7-9FE6-70164DF9E9AB.png]
출처: [NGINX에 대한 정리 #Upstream #Reverse Proxy #Proxy_pass](https://developer88.tistory.com/299)

## Nginx 무중단 배포

> Docker + GitHub Action + Nginx
> 한 인스턴스를 사용하여  **Rolling 배포** 형식으로 구현하였다
 
1. Nginx가 컨테이너A 로 요청을 라우팅 한다.
2. 새 버전이 나오면 새 컨테이너B를 띄워 새 버전을 배포한다. Spring boot 서버의 실행이 완료되면, Nginx 라우팅을 컨테이너B로 전환한다.
3. 구 버전이 돌아가던 컨테이너A는 중지시킨다.

[image:54AE2378-A179-4999-8B0A-3B1690DB5016-23864-0000064639E490CE/AA564AA0-5FED-4313-AB46-7FC1B4901C5C.png]

 GitHub Action
[issue-tracker/action.yml at BE-deploy · honeySleepr/issue-tracker · GitHub](https://github.com/honeySleepr/issue-tracker/blob/BE-deploy/.github/workflows/action.yml)
script가 길어서 따로 파일로 빼내는 방법이 나을 수 있을 것 같다.


 Rolling? Blue-Green?

> 위 배포 구조를 보면 결국 요청을 처리하는 WAS는 언제나 1개이다. 동시에 2개로 라우팅을 하지 않는다(아직 어떻게 하는줄 몰라서 그런거지만 여튼)
> 그러면 내가 하고 있는건 Rolling 배포가 아니라 Container 1개짜리 **Blue-Green 배포**에 더 가깝지 않나? 

[image:0D480A2D-1A9E-441F-9E33-1E3475F0A8E5-23864-0000064F8F51C9B9/BBB137A2-47D3-4425-B25D-1CAC0003B8AE.png]
[image:3C506E08-B104-49C7-806A-8C8397069B24-23864-0000064FA09590F1/160E7587-708B-461F-96D6-B38B0C0CD360.png]
출처 : [Infrastructure 무중단 배포의 2가지 방법 (Rolling Update, Blue-Green Update)](https://wonit.tistory.com/330)