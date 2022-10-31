# 문제 인식

일반전 업데이트를 하는 중에 이미지가 뜨지 않는 문제가 발생했다.

원인을 찾아보니 Nextjs에서 이미지를 최적화하면서 발행하는 문제였다. 이미지 url에 쿼리문이 추가되어 이미지를 찾지 못했다.
이미지가 뜨지 않는 문제뿐만 아니라, 결과입력 모달창 등에서 뜨지 않는 이미지가 가장 앞쪽에 덮여 있어서 버튼이 눌리지 않는 등의 문제가 발생했다.

<img width="503" alt="image url 쿼리" src="https://user-images.githubusercontent.com/73281190/198961337-d15c2f4b-f98b-4d2f-bf82-4f0e33d66c38.png">
<img width="740" alt="images 에러" src="https://user-images.githubusercontent.com/73281190/198961600-ceb278a4-cd39-47a4-8d3e-167280b38b02.png">


# 문제 해결

Next.js는 이미지를 사용할 때 html의 img태그가 아닌 next/image를 import해서 사용할 수 있다. 이것을 사용하게 되면 기본적으로 optimize 옵션이 활성화 된다. 이것이 활성화되면서 이미지가 최적화되고, 원본이미지의 url이 아닌 nextjs에서 생성한 url로 바뀌게 된다. next/image로 요청이 들어오면 내부적으로 imageOptimizer라는 함수를 실행시켜 결과물을 리턴시켜주는 과정을 거쳐서 발생하는 문제였다.

우선은 최적화 과정을 하지 않도록 해주었다.

```tsx
    <Image
      src={userImageUri}
      alt='prfImg'
      layout='fill'
      objectFit='cover'
      sizes='30vw'
      quality='30'
      unoptimized={true} // 해당 옵션을 넣어주면 이미지 최적화를 하지 않는다.
    />
```

### 참고

+ https://yeoulcoding.me/289
+ https://velog.io/@hhhminme/Next.js%EC%97%90%EC%84%9C-Nextimage%EC%97%90%EC%84%9C-%EC%99%B8%EB%B6%80-%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%A5%BC-%EB%AA%BB%EA%B0%80%EC%A0%B8%EC%98%A4%EB%8A%94-%EB%AC%B8%EC%A0%9C%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0-loader-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0
