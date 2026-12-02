# EX-NO-12-ELGAMAL-ALGORITHM

## AIM:
To Implement ELGAMAL ALGORITHM

## ALGORITHM:

1. ElGamal Algorithm is a public-key cryptosystem based on the Diffie-Hellman key exchange and relies on the difficulty of solving the discrete logarithm problem.

2. Initialization:
   - Select a large prime \( p \) and a primitive root \( g \) modulo \( p \) (these are public values).
   - The receiver chooses a private key \( x \) (a random integer), and computes the corresponding public key \( y = g^x \mod p \).

3. Key Generation:
   - The public key is \( (p, g, y) \), and the private key is \( x \).

4. Encryption:
   - The sender picks a random integer \( k \), computes \( c_1 = g^k \mod p \), and \( c_2 = m \times y^k \mod p \), where \( m \) is the message.
   - The ciphertext is the pair \( (c_1, c_2) \).

5. Decryption:
   - The receiver computes \( s = c_1^x \mod p \), and then calculates the plaintext message \( m = c_2 \times s^{-1} \mod p \), where \( s^{-1} \) is the modular inverse of \( s \).

6. Security: The security of the ElGamal algorithm relies on the difficulty of solving the discrete logarithm problem in a large prime field, making it secure for encryption.

## Program:
```
#include <stdio.h> 
long long int mod_exp(long long int base, long long int exp, long long int mod) { 
    long long int result = 1; 
    while (exp > 0) { 
        // If exp is odd, multiply base with result 
        if (exp % 2 == 1) 
            result = (result * base) % mod; 
 
        // Now exp must be even, so divide by 2 and square the base 
        exp = exp >> 1; // equivalent to exp = exp / 2 
        base = (base * base) % mod; 
    } 
    return result; 
} 
 
int main() { 
    long long int P, G, a, b, x, y, ka, kb; 
 
    printf("Enter the value of P: "); 
    scanf("%lld", &P);  
    printf("The value of P: %lld\n", P); 
 
    printf("Enter the value of G (Primitive root of P): "); 
    scanf("%lld", &G);  
    printf("The value of G: %lld\n\n", G); 
 
    printf("Enter the private key for Alice (a): "); 
    scanf("%lld", &a); 
    x = mod_exp(G, a, P);  


 
    printf("Enter the private key for Bob (b): "); 
    scanf("%lld", &b); 
    y = mod_exp(G, b, P); 
 
 
    ka = mod_exp(y, a, P); // Alice computes the shared key ka = y^a % P 
    kb = mod_exp(x, b, P); // Bob computes the shared key kb = x^b % P 
 
printf("\nShared secret key for Alice : %lld\n", ka); 
printf("Shared secret key for Bob : %lld\n", kb); 
return 0; 
}

```

## Output:
<img width="567" height="382" alt="image" src="https://github.com/user-attachments/assets/7ecdfbc0-316b-460b-a25b-5b31aa98e6b6" />


## Result:
The program is executed successfully.
