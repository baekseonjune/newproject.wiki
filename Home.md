## 구구단 출력하기(반복문)
	for(int a =2; a<=9; a++) {
			for(int b=1; b<=9; b++) {
				System.out.println(a+"*"+b+"="+a*b);
			}
		}

        int i = 1;
		while(i<10) {
			System.out.println(6*i);
			i=i+1;
		}


## 구구단 출력하기(변수)

	int dan=5;
		int su=9;
		System.out.println(dan*su);


## 구구단 출력(Scanner)
	public static void main(String[] args) {

	System.out.println("출력할 단을 입력하세요>>");
	Scanner scn = new Scanner(System.in);
	int number = scn.nextInt();
	System.out.println("사용자가 입력한 값 : " + number);
	
	if(number<2) {
		System.out.println("값을 잘못 입력하였습니다.");
	} else if(number>9) {
		System.out.println("값을 잘못 입력하였습니다.");
	}else {
		for(int i =1; i<10; i++) {
			System.out.println(number+"*"+i+"="+ number*i);
		}
	}
		