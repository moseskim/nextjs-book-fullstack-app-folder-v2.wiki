이 책에서는 백엔드와 프런트엔드의 여러 위치에서 `context`라는 코드를 사용하고 있습니다. Next/.js 버전 15에서는 `context` 사용 방법이 변경되어, 이 책의 설명대로 진행하다 보면 에러가 발생합니다. 다음 두 가지 방법으로 이 문제를 해결할 수 있습니다.

### 대응 방법 1: 버전을 강제 지정한다(권장)

이 책은 Next.js 버전 14를 기준으로 쓰였기 때문에 버전을 강제 지정하면 큰 변경없이 읽을 수 있습니다.

Next.js 버전 15에서는 React 버전도 변경되었으므로 React 관련 패키지 버전도 강제 지정합니다. Next.js 설치를 완료 한 뒤 VS Code를 열고, 다음 명령어를 실행합니다.

```
npm install next@14.1.4 react@18 react-dom@18
```

실행이 완료되면 `package.json`을 열고 `dependencies` 섹션에 다음과 같이 작성합니다. 이로써 이 책에서와 동일한 버전을 사용할 수 습니다.

```shell
// package.json

...

"dependencies": {
    "next": "^14.1.4",
    "react": "^18.3.1"
    "react-dom": "^18.3.1"
}
...
```

### 대응 방법 2: 코드를 변경한다

Next.js 버전 15를 그대로 사용할 때는 다음 설명을 참조해 코드를 변경해야 합니다.

이 책에서는 `context`를 사용해 URL을 취득합니다. 처음 사용하는 부분은 3장 MongoDB에서 하나의 아이템을 읽는 기능을 개발할 때입니다.

Next.js 버전 14에서는 `context` 내부에서 `context.params.id`와 같이 직접 접근했습니다. 하지만 버전 15에서는 `await`를 사용해야 하므로 다음과 같이 1행을 추가로 작성해야 합니다.

```
// 버전 14(책)
console.log(context.params.id)

// 버전 15
const params = await context.params
console.log(params.id)
```

버전 15를 사용하면서 이 책을 읽는다면 `context`를 사용할 때 위 방법을 사용하십시오.

다음은 [완성 시점의 코드](https://github.com/moseskim/nextjs-book-fullstack-app-folder-v2)를 기준으로 버전 15에 맞춰 변경해야 할 위치를 소개합니다. 먼저 백엔드 파일입니다.


```javascript
// app/api/item/readSingle/[id]/route.js (하나의 아이템을 읽는 기능)

import { NextResponse } from "next/server"
import connectDB from "../../../../utils/database"
import { ItemModel } from "../../../../utils/schemaModels"

export async function GET(request, context){
    try{
        await connectDB()
        const params = await context.params                       // 추가
        const singleItem = await ItemModel.findById(params.id)    // 변경
        return NextResponse.json({message: "아이템 읽기 성공(하나)", singleItem: singleItem})
    }catch{
        ...
```

```javascript
// app/api/item/update/[id]/route.js (아이템 수정 기능)

import { NextResponse } from "next/server"
import connectDB from "../../../../utils/database"
import { ItemModel } from "../../../../utils/schemaModels" 

export async function PUT(request, context){
    const reqBody = await request.json() 
    try{
        await connectDB()
        const params = await context.params                         // 추가
        const singleItem = await ItemModel.findById(params.id)      // 변경
        if(singleItem.email === reqBody.email){
            await ItemModel.updateOne({_id: params.id}, reqBody)   // 변경
            return NextResponse.json({message: "아이템 수정 성공"})
        }else{
            return NextResponse.json({message: "다른 사용자가 작성한 아이템입니다."})
        }
    }catch{
        ...
```

```javascript
// app/api/item/delete/[id]/route.js (아이템 삭제 기능)

import { NextResponse } from "next/server"
import connectDB from "../../../../utils/database"
import { ItemModel } from "../../../../utils/schemaModels"

export async function DELETE(request, context){
    const reqBody = await request.json()
    try{
        await connectDB()
        const params = await context.params                       // 추가
        const singleItem = await ItemModel.findById(params.id)    // 변경
        if(singleItem.email === reqBody.email){
            await ItemModel.deleteOne({_id: params.id})           // 변경
            return NextResponse.json({message: "아이템 삭제 성공"})
        }else{
            return NextResponse.json({message: "다른 사용자가 작성한 아이템입니다."})
        }
    }catch{
        ...
```

다음은 프런트엔드 관련 파일입니다.


```javascript
// app/item/readSingle/[id]/page.js (하나의 아이템을 읽는 페이지)

import Image from "next/image"  
import Link from "next/link" 

const getSingleItem = async(id) => {
    
    ...

}  

const ReadSingleItem = async(context) => {
    const params = await context.params                // 추가
    const singleItem = await getSingleItem(params.id)  // 변경
    return (
        <div className="grid-container-si">
            ...
```

```javascript
// app/item/update/[id]/page.js (아이템 수정 페이지)

"use client"
import { useState, useEffect } from "react"
import { useRouter } from "next/navigation" 
import useAuth from "../../../utils/useAuth"

const UpdateItem = (context) => {
    
    ...

    useEffect(() => {
        const getSingleItem = async() => {           //  「id」를 삭제
            const params = await context.params      // 추가                                   // ↓ 변경
            const response = await fetch(`${process.env.NEXT_PUBLIC_URL}/api/item/readsingle/${params.id}`, {cache: "no-store"})
            const jsonData = await response.json() 
            const singleItem = jsonData.singleItem
            setTitle(singleItem.title)
            setPrice(singleItem.price)
            setImage(singleItem.image)
            setDescription(singleItem.description)
            setEmail(singleItem.email) 
            setLoading(true) 
        }  
        getSingleItem()                         //  「context.params.id」를 삭제
    }, [context]) 

    const handleSubmit = async(e) => {
        e.preventDefault() 
        const params = await context.params        // 추가 
        try{                                                                               // ↓ 변경
            const response = await fetch(`${process.env.NEXT_PUBLIC_URL}/api/item/update/${params.id}`, {
                method: "PUT",
                headers: { 
                    "Accept": "application/json", 
                    "Content-Type": "application/json",
                    "Authorization": `Bearer ${localStorage.getItem("token")}`
                },
                ...

```

```javascript
// app/item/delete/[id]/page.js (아이템 삭제 페이지)


"use client"
import { useState, useEffect } from "react"
import { useRouter } from "next/navigation" 
import Image from "next/image"   
import useAuth from "../../../utils/useAuth"

const DeleteItem = (context) => {
    
    ...

    useEffect(() => {
        const getSingleItem = async() => {            //  「id」를 삭제
            const params = await context.params       // 추가                                  // ↓ 변경
            const response = await fetch(`${process.env.NEXT_PUBLIC_URL}/api/item/readsingle/${params.id}`, {cache: "no-store"})
            const jsonData = await response.json() 
            const singleItem = jsonData.singleItem
            setTitle(singleItem.title)
            setPrice(singleItem.price)
            setImage(singleItem.image)
            setDescription(singleItem.description)
            setEmail(singleItem.email) 
            setLoading(true)  
        }  
        getSingleItem()                          //  「context.params.id」를 삭제
    }, [context]) 

    const handleSubmit = async(e) => {
        e.preventDefault() 
        const params = await context.params         // 추가 
        try{                                                                               // ↓ 변경
            const response = await fetch(`${process.env.NEXT_PUBLIC_URL}/api/item/delete/${params.id}`, {
                method: "DELETE",
                headers: { 
                    "Accept": "application/json", 
                    "Content-Type": "application/json",
                    "Authorization": `Bearer ${localStorage.getItem("token")}`
                },
                ...
```
