Welcome to the JavaBook wiki!

# 자바의정석 기초편 공부


## 2021.05.27
## 4장 조건문과 반복문
* JAVA 반복문 예제 공부
    - 수열 문제는 어려워서 손도 못 대겠음.
    - 아래와 같은 문제는 생각해보다가 결국 답지를 보고 품...
    - 반복문에 조건이 필요하다면 while문 사용을 고려해볼 것. 반복문이라고 무작정 for를 사용하지 말 것.
```
		/* 1 + (-2) + 3 + (-4) ... 같은 식으로 계속 더해나갔을 때 몇까지 더해야
		총합이 100 이상이 되는지 구하시오.
		 */
		
		int num = 0;
		int sum = 0;
		
		while(true)
		{
			num = num + 1;
			
			if(num % 2 == 0)
			{
				sum -= num;
			}
			else
			{
				sum += num;
			}
			System.out.println("num : " + num);
			System.out.println("sum : " + sum);
			if(sum >= 100)
			{
				break;
			}
		}
		System.out.println(sum);
```

```
                 /* 
		사용자로부터 두개의 정수(시작,끝)을 입력받아 시작에서 끝까지의 곱을 출력하는
		프로그램을 작성하시오.
		*/
Scanner sc = new Scanner(System.in);
		
		int startnum = 0;
		int lastnum = 0;
		int result = 1;
		
		System.out.println("시작 숫자를 입력하세요.");
		startnum = sc.nextInt();
		
		System.out.println("마지막 숫자를 입력하세요.");
		lastnum = sc.nextInt();
			
		while(startnum <= lastnum) // 조건이 필요한 반복문인 경우 while 사용을 고려해볼 것
		{
			result *= startnum;
			System.out.println(result);
			startnum = startnum + 1;
			
		}
```

## 2021.05.28