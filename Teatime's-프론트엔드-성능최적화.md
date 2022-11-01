# 성능 최적화

티타임 서비스에서 지속적으로 성능을 관리해야할 핵심 영역은 데이터 변경이 자주 일어나는 페이지라고 생각했고, 따라서 예약페이지, 일정관리 페이지를 중점적으로 측정하여 개선했다. 성능 측정 도구는 LightHouse를 이용했다.

<br>

## 코드스플리팅

기존에는 첫로딩시 당장 필요하지 않는 모든 페이지에 대한 정보를 가져오고 있었다. 따라서 덩치가 큰 번들파일을 쪼개서 작게만들고, 필요한 시점에 다운 받아 성능 상의 이점을 높이기 위해 라우팅기반 코드스플리팅을 적용하게 되었다. 아래와 같이 React.lazy를 이용하여 동적 import를 적용했다.

```tsx
import { lazy, Suspense } from 'react';
import { Routes, Route } from 'react-router-dom';

const Home = lazy(() => import('@pages/Home'));
const Certification = lazy(() => import('@pages/Certification'));
const Reservation = lazy(() => import('@pages/Reservation'));
const Schedule = lazy(() => import('@pages/Schedule'));
// ...생략


const App = () => {
  return (
    <UserProvider>
      <SnackbarProvider>
        <Header />
        <Suspense fallback={<Loading text="Loading..." />}>
          <Routes>
            <Route path={ROUTES.HOME} element={<Home />} />
            <Route path={ROUTES.CERTIFICATION} element={<Certification />} />
            <Route path={ROUTES.RESERVATION} element={<Reservation />} />
            <Route path={ROUTES.SCHEDULE} element={<Schedule />} />
           {/* ...생략 */}
          </Routes>
        </Suspense>
      </SnackbarProvider>
    </UserProvider>
  );
};

export default App;
```

<br>
 
[webpack-bundle-analyzer](https://www.npmjs.com/package/webpack-bundle-analyzer)는 웹팩을 이용하여 번들링되는 모듈들을 시각적으로 표현해준다. 코드스플리팅 적용후 bundle analyzer를 이용하여 번들사이즈를 분석하였다. 기존에는 커다란 하나의 덩어리였던 번들이 각각 쪼개진 것을 확인할 수 있다. 초기 로드되는 번들사이즈는 394KB에서 236KB로 감소했다.

<img width="600" alt="splitting" src="https://user-images.githubusercontent.com/48676844/196933763-9a2e1290-48b9-4cea-a43d-9b0878869720.png">

<br>
<br>
 
## Layout Shift 방지

<img width="600" alt="layoutshift" src="https://user-images.githubusercontent.com/48676844/196940247-ef3dd9bc-fd15-4f39-bf42-71c73cd227a3.png">

LightHouse에서 Layout Shift를 줄이고 CLS를 개선하기 위해 이미지 크기를 명시하라고 안내해주는것을 확인할 수 있다. CLS(Cumulative Layout Shift)란 시각적인 안정성을 측정하는데 사용되는 기준이다. 시작위치에서 레이아웃이 얼마나 변화하는지에 대해 측정한다. 이미지에 width와 height를 지정해주면 이미지가 로드되는 동안 브라우저가 문서의 공간을 올바르게 할당하여 Layout Shift를 제거할 수 있다.

<br>

## 폰트 최적화

브라우저는 웹 페이지 렌더링 과정에서 웹 폰트가 다운로드되지 않았으면 해당 텍스트의 렌더링을 차단한다. 

> 여기서 렌더링을 차단한다는것은? CSSOM을 생성하는 과정에서 외부 웹 폰트 링크로 정의된 부분을 만나고 폰트 파일을 다운로드하기 시작한다. 그리기(paint) 단계에서 웹 폰트 파일의 다운로드가 완료되지 않았으면 브라우저는 해당 자원을 사용하는 콘텐츠의 렌더링을 차단한다. 이때 네트워크 상태는 제어하기 힘든 문제이니 웹 폰트의 용량과 텍스트가 보이지 않는 문제를 해결하는 방향으로 웹 폰트 최적화를 진행할 수 있다.

렌더링을 차단했을 때의 동작은 브라우저마다 다른데, IE 계열 브라우저는 FOUT 방식(Flash Of Unstyled Text)으로, 그 외의 브라우저는 FOIT 방식(Flash Of Invisible Text)으로 렌더링 차단을 처리한다. FOUT는 먼저 기본 텍스트를 보여주고, 다운로드가 완료되면 폰트가 적용된 텍스트를 보여준다. 반면 FOIT는 아예 안보여주다가, 다운로드가 완료되면 폰트가 적용된 텍스트를 보여준다.

<img width="600" alt="웹폰트" src="https://user-images.githubusercontent.com/48676844/196948349-3c0867f8-a0ef-47f6-b8b3-d39684cc932b.png">

티타임 서비스에서는 웹 폰트 로딩 여부에 관계없이 텍스트가 항상 보이도록 FOUT 방식을 사용한 최적화를 적용했다. `font-style`속성에 `swap`옵션을 지정하여 우선 폴백 폰트를 렌더링하고, 폰트 로드가 완료된 후에 폰트가 적용되는 것을 확인할 수 있다. 


<br>

## 개선 결과

위와 같은 성능 개선 작업 후에 두 페이지 모두 Performance를 98점으로 향상시킬 수 있었다.

<img width="907" alt="스크린샷 2022-10-20 오후 10 26 00" src="https://user-images.githubusercontent.com/48676844/196961191-c17340aa-a3de-4ff5-a097-62e7722a79c1.png">

<br>
<br>

## 같은 요청에 대한 캐싱

추가적으로, 티타임의 코치 리스트는 변경이 자주일어나지 않는 화면이므로 같은 요청을 매번 수행할 필요가 없다고 생각했다. 따라서 api 콜백함수와 캐시 시간을 받아 캐싱된 데이터가 있으면 특정 시간동안 다시 요청하지 않도록 간단한 함수를 추가했다. 

```ts
const cacheStorage: Record<string, unknown> = {};

export const cacheFetch = async <T>(
  key: string,
  apiRequestCallback: () => Promise<T>,
  cacheTime: number
): Promise<T> => {
  if (cacheStorage[key]) {
    return cacheStorage[key] as T;
  }

  const response = await apiRequestCallback();
  cacheStorage[key] = response;

  setTimeout(() => {
    delete cacheStorage[key];
  }, cacheTime);

  return response;
};
```

api 요청 코드에서는 아래와 같이 사용한다.

```ts
useEffect(() => {
    (async () => {
      try {
        const { data } = await cacheFetch(CACHE.KEY, getCoaches, CACHE.TIME);
        setCoaches(data);
      } catch (error) {
        // ... 생략
      }  
    })();
  }, []);
```

<br>

## lazy loading

추가적으로 크루의 메인페이지에서, 예약할 수 있는 코치 목록 이미지가 늘어나면서, 불러와야하는 이미지 개수가 많아졌기 때문에 lazy-loading을 적용해보았다. intersectionObserver를 이용하여 이미지를 감지하면 추가로 불러오도록 구현하였다.

먼저 useIntersectionObserver훅을 구현하였다.

```js
import { RefObject, useEffect, useState } from 'react';

const useIntersectionObserver = (
  elementRef: RefObject<Element>,
  { threshold = 0, root = null, rootMargin = '0%' }: IntersectionObserverInit
) => {
  const [entry, setEntry] = useState<IntersectionObserverEntry>();

  const isIntersecting = entry?.isIntersecting;

  const updateEntry = ([entry]: IntersectionObserverEntry[]) => {
    setEntry(entry);
  };

  useEffect(() => {
    const node = elementRef?.current;

    if (isIntersecting || !node) return;

    const options = { threshold, root, rootMargin };
    const observer = new IntersectionObserver(updateEntry, options);

    observer.observe(node);

    return () => observer.disconnect();
  }, [elementRef?.current, threshold, root, rootMargin, isIntersecting]);

  return entry;
};

export default useIntersectionObserver;
```

<br>

사용하는 컴포넌트에서는 ref, option을 받아 intersecting 상태를 이용하면 된다.

```js
const Card = () => {
  const imgRef = useRef<HTMLImageElement | null>(null);
  const entry = useIntersectionObserver(imgRef, { rootMargin: '5%' });
  const isVisible = entry?.isIntersecting;

  // ....
}

```

<br>



이제 ref를 통해 이미지가 감지되면 추가적으로 이미지를 불러오는 것을 볼 수 있다.


![lazy](https://user-images.githubusercontent.com/48676844/199239154-01de7a76-d50a-4f37-a8b6-d08413dc1acc.gif)