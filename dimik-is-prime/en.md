# Dimik OJ - Is Prime
---
This problem requires us to find out if a number is prime. 

A prime number is defined as it can only be divisible by 1 and that number. So if a number is divisible by any other number, it won't be prime. For example: 7 is a prime number because it is divisible by only 1 and 7 (the number itself). While 8 is not a prime number because other than 1 and 8, it can also be divisible by 2 and 4.

Note that, a number A is "divisible" by B means if we divide A with B ($\frac{A}{B}$) then the remainder is 0.

And by definition of prime number, 1 is not a prime number but 2 is a prime number (even though it is only divisible by 1 and 2). These are important edge cases.

Now we know the basic, we can find a naive algorithm using loop. Because a number can't be divisible by any number greater than that, we can check if that number N is divisible by any number between 2 (as it will always be divisible by 1 and it is a prime's requirement) and N-1 (as it will also always be divisible by N and it is a prime's requirement). If it does, then we can say it is not a prime number.

But remember, we need to consider two edge cases 1 and 2. Also we need to use `long long` instead of `int` as $2 \leq N \leq 10^{12}$ .

## C++ (v1)
---
```cpp
#include <bits/stdc++.h>
using namespace std;

int isPrime(long long N) {
	// edge casee handling
	if(n == 1) return 0; // actually not required as input starts from 2
	else if(n == 2) return 1;
	
	// looping and checking divisibility
	for(int i = 2; i < N; i++) {
		if(N%i == 0) {
			// divisible by i, break loop
			return 0;
		}
	}
	
	// not divisible by 2 ~ N-1
	return 1;
}

int main() {
    int t; // number of test cases
    cin >> t;
	//looping for each test case
    while(t--) {
        long long N; // input number
        cin >> N;

        if(isPrime(N)) cout << N << " is a prime" << endl;
        else cout << N << " is not a Prime" << endl;
    }
    return 0;
}
```

Now this algorithm is linear time, O(n). But for a very large number N, it must loop at most N-2 times to verify it is prime (if it isn't prime, the loop will break earlier on the first occurrence of a divisor). We can improve it slightly by looking at a key property of the divisors. Let's look at the divisors of 24.

$1 \times 24 = 24$ <br>
$2 \times 12 = 24$ <br>
$3 \times 8 = 24$ <br>
$4 \times 6 = 24$ <br>
$6 \times 4 = 24$ <br>
$8 \times 3 = 24$ <br>
$12 \times 2 = 24$ <br>
$24 \times 1 = 24$ <br>

Divisors are found in pairs. So if we linearly check them, we are only checking the left side and we have to go through all N-2 numbers. But as they are pair, only checking half of them can ensure the other half is also checked. You can't find a number larger than N/2, whose pair divisor is also larger than N/2.

So we can set the limit of the same code $\leq N/2$ and the division can be integer division without any problem.
## C++ (v2)
---
```cpp
#include <bits/stdc++.h>
using namespace std;

int isPrime(long long N) {
	// edge casee handling
	if(n == 1) return 0; // actually not required as input starts from 2
	else if(n == 2) return 1;
	
	// looping and checking divisibility
	for(int i = 2; i <= N/2; i++) {
		if(N%i == 0) {
			// divisible by i, break loop
			return 0;
		}
	}
	
	// not divisible by 2 ~ N-1
	return 1;
}

int main() {
    int t; // number of test cases
    cin >> t;
	//looping for each test case
    while(t--) {
        long long N; // input number
        cin >> N;

        if(isPrime(N)) cout << N << " is a prime" << endl;
        else cout << N << " is not a Prime" << endl;
    }
    return 0;
}
```

Though this optimization didn't improve our time complexity. But we can do a bit better than this.

Let's look at the example of 24 again. 24 has 8 divisors but it's prime divisors are only 2 and 3. All the other divisors are made by them.

$1 \times 24 = (1) \times (2 \times 2 \times 2 \times 3) = 24$ <br>
$2 \times 12 = (2) \times (2 \times 2 \times 3) = 24$ <br>
$3 \times 8 = (3) \times (2 \times 2 \times 2) = 24$ <br>
$4 \times 6 = (2 \times 2 ) \times (2 \times 3) = 24$ <br>

So it is just how we distributed the prime divisors into two groups can form different divisors. And no divisor can be made up if there exists no prime divisors.

Let's shift our focus from finding a "divisor" to finding a "prime divisor" as they ultimately produce the same result. Also we don't need to find all the prime divisor, only the first one will do. So now we can limit or search up to $\sqrt{N}$ because if there is a prime factor larger than $\sqrt{N}$, it's pair must be smaller than $\sqrt{N}$, otherwise their multiplication will exceed N.
## C++ (v3)
---
```cpp
#include <bits/stdc++.h>
using namespace std;

int isPrime(long long N) {
	// edge casee handling
	if(n == 1) return 0; // actually not required as input starts from 2
	else if(n == 2) return 1;
	
	// looping and checking divisibility
	for(int i = 2; i <= sqrt(N); i++) {
		if(N%i == 0) {
			// divisible by i, break loop
			return 0;
		}
	}
	
	// not divisible by 2 ~ N-1
	return 1;
}

int main() {
    int t; // number of test cases
    cin >> t;
	//looping for each test case
    while(t--) {
        long long N; // input number
        cin >> N;

        if(isPrime(N)) cout << N << " is a prime" << endl;
        else cout << N << " is not a Prime" << endl;
    }
    return 0;
}
```

This is a much better approach. Suppose N = 100000000, then the number of loop requires -
1. v1 = 99999998
2. v2 = 49999999 (50% faster than v1)
3. v3 = 9999 (99.99% faster than v1, )