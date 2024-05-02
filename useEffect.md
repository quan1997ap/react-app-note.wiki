## Sử dụng

**useEffect** cho phép chúng ta sử lý logic trong lifecycle methods(  hàm sẽ được gọi mỗi khi có gì đó ảnh hưởng đến components = **componentDidMount** + **componentDidUpdate** )

```   
import React, { useState, useEffect } from 'react';
import './style.scss';

export const ListTopic = () => {
    const [user, setUserInfo] =  useState({name: 'quan', age: '12'});

    /*
     React chạy các effects sau mỗi render — bao gồm lần render đầu tiên
     Tham số t3
     [user.name] = Chỉ chạy useEffect khi user.name đổi
     [] = useEffect sẽ k chạy
     Bỏ trống chạy khi bất kì một state nào đổi
    */
    useEffect( () => {
        console.log( 'useEffect for name' ,user)
    }, [user.name])

    useEffect( () => {
        console.log( 'useEffect for name + age' ,user);
        // return 1 function, sẽ được gọi ngay trước khi componentWillUnmount
        return () => {
            console.log('componentWillUnmount')
        }
    }, [])

    // thay đổi thông tin user
    const changeUserInfo = () => {
        setUserInfo({name: 'quan' + Math.random(), age: Math.random()})
    }

    return (
        <div>
            <h3>list</h3>
            <button className='button-custom'
             onClick={() => changeUserInfo() }>
               {user?.name} -  {user?.age}
            </button>
        </div>
    );
    
} 
```

## Kết luận
**1. Tham số thứ 1**
   - Function sẽ thực hiện khi gọi setState
**2. Tham số thứ 2**
   - useEffect Sẽ thực hiện khi state nào thay đổi
**3. useEffect return function ( ~ componentWillUnmount ) **
   - Function này sẽ thực thi trước khi mà component đó được Unmount.

Như vậy hàm useEffect() chỉ được gọi 2 lần: 1 lần khi render components, 1 lần khi set name thành "TrungHC".
