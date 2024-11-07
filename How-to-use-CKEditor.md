CKEditor 컴포넌트 생성하기
---
```
<CKEditor editor={ClassicEditor} config={editorConfig}/>
```

CKEditor 에디터 내에 있는 텍스트를 서식은 HTML 태그로 바꾸고 문자열로 가져오기
---
```
const [editorData, setEditorData] = useState('');

    // CKEditor에서 데이터가 변경될 때마다 상태를 업데이트
    const handleEditorChange = (event, editor) => {
        setEditorData(editor.getData());
    };

<CKEditor editor={ClassicEditor} config={editorConfig} onChange={handleEditorChange} />
```

위 코드대로 작성하면 에디터의 값이 바뀔 때마다 editorData에 서식이 HTML태그로 바뀐 문자열이 저장된다.

서식이 HTML태그로 바뀐 문자열을 HTML 서식으로 실행해서 출력하기
---
```
<div dangerouslySetInnerHTML={{ __html : editorData }} />

dangerouslySetInnerHTML={{ __html : 문자열 }}
```

위 DOM 속성이 리액트에서 문자열을 HTML로 실행할 수 있게 하는 속성이다.
