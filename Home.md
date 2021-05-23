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
	System.out.println(number+"*1"+"="+number*1);
	System.out.println(number+"*2"+"="+number*2);
	System.out.println(number+"*3"+"="+number*3);
	System.out.println(number+"*4"+"="+number*4);
	System.out.println(number+"*5"+"="+number*5);
	System.out.println(number+"*6"+"="+number*6);
	System.out.println(number+"*7"+"="+number*7);
	System.out.println(number+"*8"+"="+number*8);
	System.out.println(number+"*9"+"="+number*9);
		