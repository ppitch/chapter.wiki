## 함수
    a = 10
    def foo(x=a):
        return x
    a = 5
    print foo()  #---> 10으로 출력됨
    print foo(5) #--->  5로 출력됨

    def foos(x, items=[]):
        items.append(x)
        return items

    foos(1)
    foos(2)
    foos(3)

    for i in foos():
        print i