# question-8-of-1000
bài 8
int n; float S = 1.0/2.0;
	printf ("nhap so n: ");
	scanf ("%d",&n);
	for (float i = 1; i <= n; i++) {
		S = S + (2*i + 1)/(2*i + 2);
	}
	printf ("Tong S(%d): %f",n,S);
	return 0;
