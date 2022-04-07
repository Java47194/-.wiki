Welcome to the - wiki!
## for문 연습
* list 1(for을 이용해 짝수 인지 홀수인지 알수있는 프로그램)
```
import java.util.*;
public class 연습4 {
	

	public static void main(String[] args) {
		// TODO Auto-generated method stub
Scanner sc =new Scanner(System.in);
System.out.println("값을 입력하세요>");
int i;
i = sc.nextInt();
if(i%2==0) {
	System.out.println( i +"는 짝수입니다" );	
}
else if(i%2!=0) {
	System.out.println( i +"는 홀수입니다" );	
}
	}

}

```
* list 2
```
import java.util.*;
public class 연습4 {
	

	public static void main(String[] args) {
		
Scanner sc =new Scanner(System.in);
int i, j;

System.out.println("두개의 값을 입력하세요");

i=sc.nextInt();
j=sc.nextInt();

if(i==j) {
	System.out.printf("%d %d두 숫자는 같은수입니다%n",i ,j);
	}
else if(i<j) {
	System.out.printf("%d보다 %d가 큽니다",i ,j);
}

else {
	System.out.printf("%d보다 %d가 큽니다",j ,i);
}

	
```
