이 책에서는 초보자를 대상으로 하는 입문서이며, 데이터 조작에 관한 기능들(읽기/생성하기/수정하기/삭제하기)를 백엔드와 프런트엔드 양쪽에서 확실하게 개발하는 방법으로 진행합니다.

하지만 6장에서 잠깐 소개한 React의 새로운 기능인 서버 컴포넌트를 사용하면 데이터 읽기를 수행할 때 API 서버를 경유하지 않고 데이터베이스에 직접 접근해서 실행할 수 있습니다. 해당 방법을 간단히 소개합니다.

9장의 개발 완료 시점에 '모든 아이템 데이터를 얻는 페이지(`page.js`)'의 코드는 다음과 같습니다.

```javascript
// page.js

import Link from "next/link"
import Image from "next/image"

const getAllItems = async() => {
    const response = await fetch(`${process.env.NEXT_PUBLIC_URL}/api/item/readall`, {cache: "no-store"})
    const jsonData = await response.json()
    const allItems = jsonData.allItems
    return allItems
}

const ReadAllItems = async() => {
    const allItems = await getAllItems()
    return (
        ...
```

`getAllItems`로 API 서버에 접근해 모든 아이템 데이터를 얻는 것을 알 수 있습니다. 하지만 React 서버 컴포넌트에서는 데이터를 얻을 때 데이터베이스에 직접 접근할 수 있으므로 `getAllItems` 안을 다음과 같이 치환할 수 있습니다.

```javascript
// page.js

import Link from "next/link"
import Image from "next/image"
import connectDB from "../app/utils/database"            // 추가
import { ItemModel } from "../app/utils/schemaModels"    // 추가

const getAllItems = async() => {
    // ↓ 변경
    await connectDB()                            
    const allItems = await ItemModel.find() 
    // ↑ 변경
    return allItems
}

const ReadAllItems = async() => {
    const allItems = await getAllItems()
    return (  
        ...
```

`getAllItems` 안의 코드는 백엔드쪽의 `/app/api/item/readall/route.js`에 기술되어 있는 '모든 아이템 데이터를 얻는 코드'와 기본적으로 같다는 것을 알 수 있습니다.</p>

변경한 내용을 저장한 뒤 브라우저에서 `http://localhost:3000`를 열면, 모든 아이템 데이터가 확실하게 반환되는 것을 알 수 있습니다.</p>

같은 방법으로 '하나의 아이템을 읽는 페이지' 코드도 변경할 수 있습니다. `/app/item/readsingle/[id]/page.js`를 열고 다음과 같이 코드를 변경해 봅니다.

```javascript
// /app/item/readsingle/[id]/page.js

import Image from "next/image"  
import Link from "next/link" 
import connectDB from "../../../utils/database"              // 추가
import { ItemModel } from "../../../utils/schemaModels"      // 추가

const getSingleItem = async(id) => {
    // ↓ 변경
    await connectDB()
    const singleItem = await ItemModel.findById(id)
    // ↑ 변경
    return singleItem 
}  

const ReadSingleItem = async(context) => {
    const singleItem = await getSingleItem(context.params.id)
    return (
        ...
```
