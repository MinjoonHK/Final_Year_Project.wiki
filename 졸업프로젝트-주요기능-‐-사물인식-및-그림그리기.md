## 📌설명
index.ts 파일에 axios의 interceptor 를 이용하여 axios 요청시 localhost://5000 을 매번 적는 수고를 덜어내었습니다.<br/>
TypeScript 의 사용을 위해 tsconfig.json을 정의해 주었습니다.<br/>
server.ts 에서는 클라이언트의 요청종류 (메일,Auth,dashboard) 의 따라 Router 를 통해 그에 해당하는 manager (controller) 로 연결합니다. 이후 클라이언트에서 요청된 동작을 수행하여 요청한 값을 반환합니다.

#### 💻Code