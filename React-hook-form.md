## input field와 다른 ui컴포넌트 연동

- 디자이너가 요구한 ui
    - 프로필 사진 변경 폼은 기존의 file type input을 사용하기 보단, 버튼을 이용해 ui를 구성해야 요구사항을 만족할 수 있을 것 같았다.
    - 직접 input의 스타일을 커스텀하는 것 보단 버튼을 사용하는 것이 이득이 클 것이라 생각됐다.
- field ref를 커스텀 ref와 연동
    - field.ref는 input과 hook form을 연동시킨다.
    - e를 이용해 input태그에 접근 가능하다. field와 buttonRef를 연동시킨다.
    - button의 onClick은 buttonRef를 click하고, input의 onChange가 호출된다.
    
    ```jsx
    const thumbnail: UseControllerReturn<FormThumbnailDataType, "thumbnail">;
    const {field} = thumbnail
    <input
              type="file"
              hidden
              id="thumbnail"
              name={field.name}
              ref={e => {
                field.ref(e)
                buttonRef.current = e
              }}
              onChange={handleUpload}
              accept="image/*"
            />
    ```
    
- 복잡한 form ui를 요구받아도 구현 가능
    - 만약에, 기존 input,label 등을 스타일링하는 것 보다 스타일된 컴포넌트를 구현하거나 사용하는 것이 이득일 때 해당 방법을 사용할 수 있다.

## Chexkbox에서 체크 시 폼 데이터에 값이 전달이 안되던 이슈

- event속성의 target.checked 이벤트 값과 useForm의 Form 데이터가 연동이 안되던 점.
    - checkbox form을 react-hook-form을 이용해 구성했다.
    - 하지만, default value가 false인 폼들은 체크를 두번해줘야 제대로 동작했고 이는 ux적으로 이슈가 생길 것으로 판단했다.
    - 디버깅 과정 중 event.target.checked는 초기에 항상 false임을 발견했다.
- 각 폼을 useWatch로 얻어온 value를 이용해 관리
    - useWatch는 폼의 특정 데이터를 얻어올 수 있고 getValues와 달리 리랜더링을 발생기킨다.
    - field.onChange에 !value를 넣어줘 강제로 갱신시켰다.
- 강제 리랜더링
    - getValues를 사용하면 리랜더링이 발생하지 않고, react-hook-form은 폼 데이터가 변경돼도 최적화를 위해 리랜더링이 발생하지 않는다.
    - 하지만, 체크박스는 checked로 체크여부가 관리되고 이것이 제대로 동작하지 않으므로 직접 상태를 주입하고 리랜더링을 발생시켜야한다고 판단됐다.
    - 이를 이용하면 성능적으로는 불이익이 있으나, 폼의 상태를 변경해도 큰 스타일과 레이아웃 변화는 없었고 테스트해봤더니 특별한 병목은 발생하지 않았다.
- 이슈 해결
    - 이슈를 해결했다.
    - 하지만 이 방법은 react-hook-form의 철학과는 맞지 않는다고 생각한다. 따라서 코드 품질 향상을 위한 고민이 필요하다.

## Proivder를 활용한 유효성 코드 간소화.

### 어려웠던 점

회원가입과 리뷰 작성 기능안의 입력 필드 처리에 어려움을 겪었습니다.
아이디, 비밀번호, 이메일, 3단계 인증, 약관동의 체크박스, 카테고리 탭 등 다양한 정보의 유효성을 검증해야 했고, 각 데이터 타입이 다르고 추적이 어려워 코드의 복잡성이 높아졌습니다. 이로 인해 데이터 추적과 디버깅에 어려움을 겪어 유효성 검사를 확인하는 과정에서 난항을 겪었습니다.

### 개선 방향

이를 해결하기 위해 코드의 복잡함을 해결하고 폼 데이터 처리에 도움을 주는 useForm 라이브러리를 도입했습니다.
먼저 폼의 복잡함을 줄이기 위해서는 현재 폼에서 데이터의 응집과 추상화가 필요하다 생각했습니다.  총 두가지 파일로 분리 해 추상화 했습니다. 폼 유효성 규칙을 모아놓은 파일, 입력필드를 처리하기 위한 로직으로 분리 했고 각 입력 필드에는 필요한 입력 필드를 처리하기 위한 데이터만 추상화 해 간소화 했습니다.

```tsx

//useForm 커스텀
const 리뷰폼유효성검사 = () => {
  const {control} = useFormContext<IfReviewRequest>()

  const thumbnails = useController({
    name: 'thumbnails', // defaultsvalues 저장한 객체 키
    control,
    //규칙
  })

  const dayType = useController({
    name: 'dayType', // defaultsvalues 저장한 객체 키
    control,
    //유효성 검사와 규칙
    rules: {
      ...reviwFormValidation.dayType,
    },
  })
  //.... 8개 나머지 생략
  return {
    thumbnails, // 각 입력필드에는 추상화한 데이터만 전달
    dayType,
    duration,
    ...기타
  }
}

export default useFormValidateReview

//유효성 규칙 파일.tsx

const 유효성규칙들 = {
  dayType: {
    validate: (item: string) => {
      return item.length !== 0 || '데일리를 선택해주세요'
    },
  },
  duration: {
    validate: (item: string) => {
      console.log(item, 'item')
      return item.length !== 0 || '지속력을 선택해주세요'
    },
  },
.../// 나머지 생략
}

```

### 결과

`Provider` 아래에서는 제공된 컨텍스트를 통해 어디서든 폼 데이터에 접근할 수 있어 Props drilling을 줄일 수 있었고, 또한 입력 필드를 처리하기 위한 필수적인 메서드들을 제공하고 있어 원래라면 코드로 따로 반복적으로 구현해야 할 코드를 획기적으로 줄여 유지 보수를 개선하는 데 도움이 되었습니다.