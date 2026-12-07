# EX. NO: 1(A) : IMPLEMENTATION OF CAESAR CIPHER

## AIM:
To implement the simple substitution technique named Caesar cipher using C language.

## ALOGORITHM:

STEP-1: Read the plain text from the user.

STEP-2: Read the key value from the user.

STEP-3: If the key is positive then encrypt the text by adding the key with each character in the plain text.

STEP-4: Else subtract the key from the plain text.

STEP-5: Display the cipher text obtained above.

## PROGRAM:
```
#include <stdio.h>
#include <string.h>
int main()
{
    char text[100];
    int key, i;
    printf("Enter plaintext: ");
    scanf("%s", text);
    printf("Enter key: ");
    scanf("%d", &key);
    for(i = 0; text[i] != '\0'; i++)
        text[i] = text[i] + key;
    printf("Cipher text: %s", text);
    return 0;
}
```

## OUTPUT:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6763b64b-c455-40f7-a424-c496961d8a7b" />

## RESULT :
 Thus the implementation of ceasar cipher had been executed successfully.
