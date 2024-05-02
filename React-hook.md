https://vi.reactjs.org/docs/hooks-overview.html

## Quy tắc chung

- Chỉ gọi Hooks trên cùng. Không gọi Hooks bên trong vòng lặp, điều kiện, hoặc các hàm lồng nhau.

- Chỉ gọi Hooks từ các React components dạng hàm. Không gọi Hooks từ hàm JavaScript bình thường. (Chỉ có một chỗ khác đúng để gọi Hooks — Hooks tuỳ chọn của bạn. Chúng ta sẽ học vào chúng sau.)


## Main: 

**1. useState** cho phép chúng ta sử dụng state trong functional components

**2. useEffect** cho phép chúng ta sử lý logic trong lifecycle methods(  hàm sẽ được gọi mỗi khi có gì đó ảnh hưởng đến components = **componentDidMount** + **componentDidUpdate** )