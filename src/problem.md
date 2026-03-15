
1-1  useState 함수 만드는 문법 (빈칸작성)
import { useState } from "react";

function App (){

  let [title] = useState(['강원도', '경기도', '제주도']);

  return (
    <div>
      <Modal title={title}   ></Modal>
    </div>
  )
  function Modal( props ){

  return (

    <div className="modal">

      <h4>{ props.title[0] }</h4>

      <p>날짜</p>

      <p>상세내용</p>

    </div>

  )

}

export default App
}

1 -2  props로 부모 -> 자식 state 전송하는 법 (빈칸작성)



import './App.css';

import {useState} from 'react'



function App() {

  let [fruit, setFruit  ] = useState('사과');

  return (

    <>

      <h4>{fruit}</h4>

      <button onClick={()=>{

        setFruit('수박');

      }}>click</button>

    </>



  );



}







export default App

## 2. 동적파람 
/detail/:paramId 

Detail(props)
let { paramId } = useParams();
2    동적 라우팅 param 문법 작성의 예


http://localhost:3000/detail/1

http://localhost:3000/detail/2
<Route path="/detail/:paramId" element={<Detail fruit={fruit} />} />

function Detail(props) {
  let { paramId } = useParams(); // paramId는 문자열로 오기 때문에 숫자로 바꿔줘야 한다.



## 3. react 훅 종류 
useState
useEffect
useRef
useMemo
useCallback 

## 4. 상태관리 라이브러리 
redux
recoil
Zustand 

## 5. 리덕스를 사용하는 3가지 규칙 
1) 하나의 애플리케이션 안에는 하나의 스토어가 있다
2) 상태는 읽기 전용이다.
3) 변화를 일으키는 함수, 리듀서는 순수함수여야한다.