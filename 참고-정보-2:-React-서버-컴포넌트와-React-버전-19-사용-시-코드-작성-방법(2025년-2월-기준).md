React 서버 컴포넌트 및 React 버전 19를 사용해 프런트엔드쪽 수정 페이지와 삭제 페이지를 작성하는 방법을 소개합니다.

### RSC와 React v19 도입

이번 장에서는 React 클라이언트 컴포넌트를 사용해 수정, 삭제 페이지 전체를 개발했습니다. 이것은 입문서로서의 쉽게 읽을 수 있도록 하는 것을 우선했기 때문입니다. 하지만 이 페이지들은 '전체를 React 서버 컴포넌트로 만들고 `form` 부분만 클라이언트 컴포넌트로 만드는' 구조로 개발할 수도 있습니다. 그리고 사실 이와 같이 'React 클라이언트 컴포넌트 사용 최소한으로 하는' 설계야말로, Next.js App 라우터에서 React  서버 컴포넌트를 기본으로 하는 이유입니다.

여기에서는 삭제 페이지 '전체를 React 서버 컴포넌트로 만들고, `form` 부분만 클라이언트 컴포넌트로 만드는' 방법과 수정 페이지 '전체를 React 서버 컴포넌트로 만들고, `form` 부분만 클라이언트 컴포넌트로 만든 뒤 React 버전 19(2024년 12월 안정 버전 릴리스)의 새로운 기능을 적용하는' 방법을 간단하게 소개합니다. 

**React 서버 컴포넌트를 사용한 삭제 페이지**

삭제 페이지부터 만듭니다. 가장 먼저 '하나의 아이템 데이터를 얻는' 코드를 다른 파일에서도 사용할 수 있게 합니다. 하나의 아이템을 얻는 파일을 열고 `getSingleItem`에 `export`를 추가합니다.

```javascript
// app/item/readsingle/[id]/page.js

import Image from "next/image"
import Link from "next/link"

// ↓ 추가
export const getSingleItem = async(id) => {
    const response = await fetch(`http://localhost:3000/api/item/readsingle/${id}`)
    const jsonData = await response.json() 
    const singleItem = jsonData.singleItem
    return singleItem 
} 

const ReadSingleItem = async(context) => {
    ...
```

준비를 마쳤습니다. 다음은 삭제 페이지입니다. `delete` 폴더 안의 `[id]` 폴더에 새로운 파일인 `form.js`를 만듭니다.

![](https://github.com/moseskim/nextjs-book-fullstack-app-folder-v2/blob/master/images/wiki/rsc-delete-1.jpg)

이 `form.js`에 `page.js`의 삭제 페이지 코드를 모두 이동합니다

```javascript
// app/item/delete/[id]/form.js

"use client"
import { useState, useEffect } from "react"
import { useRouter } from "next/navigation"
import Image from "next/image"
import useAuth from "../../../utils/useAuth" 

const DeleteItem = (context) => {
    const [title, setTitle] = useState("")
    const [price, setPrice] = useState("")
    const [image, setImage] = useState("")


                    ....


                    <p>{description}</p>
                    <button>삭제</button>
                </form>
            </div>
        )
    }else{
        return <h1>권한이 없습니다.</h1>
    } 
}

export default DeleteItem
```

코드를 이동한 뒤의 `page.js`에는 다음 코드를 작성합니다. 이 코드에서는 '하나의 데이터를 얻어 `context`와 함께 `<Form>` 태그에 전달하는」 동작만 하지만,여기에는 `use client`라고 기술하지 않았기 때문에, 이 페이지 전체는 React 서버 컴포넌트임을 알 수 있습니다.</p>

```javascript
// app/item/delete/[id]/page.js

import Form from "./form"
import { getSingleItem } from "../../readsingle/[id]/page"

const DeleteItem = async(context) => {
    const params = await context.params
    const singleItem = await getSingleItem(params.id)
    return (
        <div>
            <h1 className="page-title">아이템 삭제</h1>
            <Form params={params} singleItem={singleItem}/>
        </div>
    )
}

export default DeleteItem
```

다음은 `form.js`를 열고 다음 코드를 삭제합니다.

```javascript
// app/item/delete/[id]/form.js

"use client"
import { useState, useEffect } from "react"       // 삭제
import { useRouter } from "next/navigation"
import Image from "next/image"
import useAuth from "../../../utils/useAuth" 

const DeleteItem = (context) => {
    // ↓ 삭제
    const [title, setTitle] = useState("")
    const [price, setPrice] = useState("")
    const [image, setImage] = useState("")
    const [description, setDescription] = useState("")
    const [email, setEmail] = useState("") 
    // ↑ 삭제

    const router = useRouter()
    const loginUserEmail = useAuth() 

    // ↓ 삭제
    useEffect(() => {
        const getSingleItem = async() => {
            const params = await context.params
            const response = await fetch(`http://localhost:3000/api/item/readsingle/${params.id}`)
            const jsonData = await response.json() 
            const singleItem = jsonData.singleItem
            setTitle(singleItem.title)
            setPrice(singleItem.price)
            setImage(singleItem.image)
            setDescription(singleItem.description)
            setEmail(singleItem.email) 
        } 
        getSingleItem()
    }, [context])
    // ↑ 삭제

    const handleSubmit = async(e) => {
        ...
```

데이터를 얻는 `useEffect`, 그 데이터를 일시 보관하는 `useState` 부분을 삭제했습니다. 하지만 데이터는 이미 `page.js`에서 얻었으므로 해당 데이터를 전달할 수 있습니다. `context`를 `props`로 변경합니다.

```javascript
// app/item/delete/[id]/form.js

"use client"
import { useRouter } from "next/navigation"
import Image from "next/image"
import useAuth from "../../../utils/useAuth" 

const DeleteItem = (props) => {               // 변경
    const router = useRouter()
    const loginUserEmail = useAuth() 

    const handleSubmit = async(e) => {
        ...
```

이 `props` 안에는 `page.js`에서 전달된 `params`와 하나의 아이템 데이터가 들어있는 `singleItem`가 있습니다. 이것을 사용합니다.

```javascript
// app/item/delete/[id]/form.js

    ...

    const handleSubmit = async(e) => {
        e.preventDefault()
        const params = await context.params     // 삭제
        try{                                                                       // ↓ 변경
            const response = await fetch(`http://localhost:3000/api/item/delete/${props.params.id}`, {
                method: "DELETE",
                headers: {

                    ...
    
    }
                            // ↓ 변경
    if(loginUserEmail === props.singleItem.email){         
        return (
            <div>
                <h1 className="page-title">아이템 삭제</h1>       // 삭제
                <form onSubmit={handleSubmit}>
                    <h2>{props.singleItem.title}</h2>       // 변경
                    <Image src={props.singleItem.image} width={750} height={500} alt="item-image" priority/>   // 변경
                    <h3>¥{props.singleItem.price}</h3>   // 변경
                    <p>{props.singleItem.description}</p>   // 변경
                    <button>삭제</button>
                </form>
            </div>
        )
    }else{
        return <h1>권한이 없습니다.</h1>
    } 
}

export default DeleteItem
```

Next.js의 App 라우터의 React 서버 컴포넌트에서는 `loading.js`이라는 파일을 같은 폴더 안에 만들면 그것을 로딩으로서 사용합니다. `loading.js`를 만듭니다.

![](https://github.com/moseskim/nextjs-book-fullstack-app-folder-v2/blob/master/images/wiki/rsc-delete-2.jpg)

파일에 다음 코드를 작성합니다.

```javascript
// app/item/delete/[id]/loading.js

const Loading = () => <h2>Loading...</h2>

export default Loading
```

이것으로 삭제 페이지를 최신 흐름에 맞는 설계로 변경했습니다. 수정 페이지를 변경하는 방법도 삭제 페이지와 거의 같습니다. 그리고 `form.js`를 클라이언트 컴포넌트로 만든 이유에 관해 설명합니다. 이 페이지에서 사용하고 있는 `useAuth.js` 안에 `useEffect` 코드는 클라이언트 컴포넌트만 사용할 수 있기 때문입니다.

**리액트 서버 컴포넌트와 React v19를 사용한 수정 페이지**


`update` 폴더의 `[id]` 폴더 안에 새로운 파일인 `form.js`를 만듭니다.

![](https://github.com/moseskim/nextjs-book-fullstack-app-folder-v2/blob/master/images/wiki/rsc-update-1.jpg)

여기에 `page.js` 코드를 모두 이동하고, 이동한 뒤 `page.js`에는 다음 코드를 작성합니다.

```javascript
// app/item/update/[id]/page.js

import Form from "./form"
import { getSingleItem } from "../../readsingle/[id]/page"

const UpdateItem = async(context) => {
    const params = await context.params
    const singleItem = await getSingleItem(params.id)
    return (
        <div>
            <h1 className="page-title">아이템 수정</h1>
            <Form params={params} singleItem={singleItem}/>
        </div>
    )
}

export default UpdateItem
```

`form.js`의 코드는 다음과 같이 수정합니다.

```javascript
// app/item/update/[id]/form.js

"use client"
import { useState, useEffect } from "react"            // 삭제
import { useRouter } from "next/navigation"
import useAuth from "../../../utils/useAuth"

const UpdateItem = (context) => {                    //  「context」를  「props」로 변경
    // ↓ 삭제
    const [title, setTitle] = useState("")
    const [price, setPrice] = useState("")
    const [image, setImage] = useState("")
    const [description, setDescription] = useState("")
    const [email, setEmail] = useState("") 
    // ↑ 삭제    

    const router = useRouter()
    const loginUserEmail = useAuth()

    // ↓ 삭제
    useEffect(() => {
        const getSingleItem = async() => {
            const params = await context.params
            const response = await fetch(`http://localhost:3000/api/item/readsingle/${params.id}`)
            const jsonData = await response.json() 
            const singleItem = jsonData.singleItem
            setTitle(singleItem.title)
            setPrice(singleItem.price)
            setImage(singleItem.image)
            setDescription(singleItem.description)
            setEmail(singleItem.email) 
        } 
        getSingleItem()
    }, [context])
    // ↑ 삭제  

    const handleSubmit = async(e) => {
        e.preventDefault()
        const params = await context.params               // 삭제
        try{                                                                      // ↓ 변경
            const response = await fetch(`http://localhost:3000/api/item/update/${props.params.id}`, {
                method: "PUT",
                headers: { 
                   
                ...

    }
                         // ↓ 변경   
    if(loginUserEmail === props.singleItem.email){
        return (
            <div>
                <h1 className="page-title">아이템 수정</h1>         // 삭제
                <form onSubmit={handleSubmit}>
                
                    // ↓ 「value」를 「defaultValue」로 변경하고, 「props.singleItem.」을 추가
                    <input defaultValue={props.singleItem.title} onChange={(e) => setTitle(e.target.value)} type="text" name="title" placeholder="아이템명" required/>
                    
                    <input defaultValue={props.singleItem.price} onChange={(e) => setPrice(e.target.value)} type="text" name="price" placeholder="이미지" required/>
                    
                    <input defaultValue={props.singleItem.image} onChange={(e) => setImage(e.target.value)} type="text" name="image" placeholder="이미지" required/>
                    
                    <textarea defaultValue={props.singleItem.description} onChange={(e) => setDescription(e.target.value)} name="description" rows={15} placeholder="商品説明" required></textarea>
                    // ↑ 「value」를 「defaultValue」로 변경하고, 「props.singleItem.」을 추가

                    <button>수정</button>
                </form>
            </div>
        )
    }else{
        return <h1>권한이 없습니다.</h1>
    } 
}

export default UpdateItem
```

`loading.js`을 만들고 다음 코드를 작성합니다.

![](https://github.com/moseskim/nextjs-book-fullstack-app-folder-v2/blob/master/images/wiki/rsc-update-2.jpg)

```javascript
// app/item/update/[id]/loading.js

const Loading = () => <h2>Loading...</h2>

export default Loading
```

여기까지는 삭제 페이지와 같습니다.

이제부터는 React 버전 19에서 추가된 Actions 기능을 도입해 코드를 수정합니다. `<form>` 태그에 `action` 속성을 사용해 function를 전달하는 기능으로, 입력된 데이터는 `formData`를 사용해 얻을 숭 ㅣㅆ습니다. `handleSubmit` 부분을 다음과 같이 수정합니다.

```javascript
// app/item/update/[id]/form.js

const handleSubmit = async(formData) => {      // 변경
    e.preventDefault()                         // 삭제
    try{
        const response = await fetch(`http://localhost:3000/api/item/update/${props.params.id}`, {
            method: "PUT",
            headers: { 
                "Accept": "application/json", 
                "Content-Type": "application/json",
                "Authorization": `Bearer ${localStorage.getItem("token")}`
            },
            body: JSON.stringify({
                // ↓ 변경
                title: formData.get("title"),
                price: formData.get("price"),
                image: formData.get("image"),
                description: formData.get("description"),
                // ↑ 변경
                email: loginUserEmail
            })
        })
        const jsonData = await response.json()
        ...
```

`formData.get()`의 괄호(`()`) 안에 쓰인 문자는 `<input>` 및 `<textarea>` 태그의 `name` 속성입니다.

마지막으로 `<form>` 태그의 `submit`을 `action`으로 변경하고, `onChange` 부분은 모두 삭제합니다. 수정한 코드는 다음과 같습니다.

```javascript
// app/item/update/[id]/form.js

 <form action={handleSubmit}>
    <input defaultValue={props.singleItem.title} type="text" name="title" placeholder="아이템명" required/>
    <input defaultValue={props.singleItem.price} type="text" name="price" placeholder="가격" required/>  
    <input defaultValue={props.singleItem.image} type="text" name="image" placeholder="이미지" required/>    
    <textarea defaultValue={props.singleItem.description} name="description" rows={15} placeholder="제품 설명" required></textarea>
    <button>수정</button>
</form>
```

이것으로 React 서버 컴포넌트와 React 버전 10의 신기능을 사용해 삭제 페이지와 수정 페이지를 변경했습니다.