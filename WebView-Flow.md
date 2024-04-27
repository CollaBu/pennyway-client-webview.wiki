### WebView 시나리오

![기본 시나리오](https://github.com/CollaBu/pennyway-client-webview/assets/44726494/e4ceea16-b60e-42d7-802a-76383c0e4ac5)

1. Swift WKWebView를 이용하여 WebView를 로드한다.
2. WebView -> Swift, AccessToken을 요청한다.
3. Swift -> WebView, AccessToken을 응답한다.

![토큰 시나리오](https://github.com/CollaBu/pennyway-client-webview/assets/44726494/3d44db00-a678-4e95-ab89-3e78a7d24de9)

1. Swift -> WebView, AccessToken 전달
2. WebView -> Server, 데이터 요청
3. Server -> WebView, 데이터 만료 응답
4. WebView -> Swift, 토큰 만료 메시지 전달
5. Swift -> Server, 토큰 재발급 요청
6. Server -> Swift, AccessToken 재발급
7. Swift -> WebView, AccessToken 전달
8. WebView -> Server, 데이터 재요청