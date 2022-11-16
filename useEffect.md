### 2. useEffect 
```   
 // State
 const [fullName, setFullName] = useState({name: 'name', familyName: 'family'});
 const [title,setTitle] = useState('useEffect() in Hooks');

```
 useEffect(() => {
        console.log('useEffect has been called!');
        setFullName({name:'TrungHC',familyName: 'HCT'});

      // return 1 function, sẽ được gọi ngay trước khi componentWillUnmount
      return () => {
         window.removeEventListener('click', clicked)
      }

 }, [fullName.name] );
```

* 1. Tham số thứ 1. Function sẽ thực hiện khi gọi setState
* 2. Tham số thứ 2. useEffect Sẽ thực hiện khi state nào thay đổi
* 3. useEffect return function ( ~ componentWillUnmount ) . Function này sẽ thực thi trước khi mà component đó được Unmount.

Như vậy hàm useEffect() chỉ được gọi 2 lần: 1 lần khi render components, 1 lần khi set name thành "TrungHC".
