* 배열, Collection 전환
```
        final int LIMIT = 10;
        String source = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";

        String [] strArr = source.split("");

        List list = Arrays.asList(strArr);

        List <String> list2 = list.subList(0,10);
        
        String [] returnArr = list2.toArray(new String [list2.size()]);

```

* Map에서 Iterator 사용하기
```
Map map = new HashMap();
        
Iterator it = map.keySet().iterator();
```