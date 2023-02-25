Welcome to the Kamalesh---Praveen-N wiki!

Hi Kamalesh,

Please find the below few questions from the first module,

1. How many keywords in C?, Give any 4 key words with examples.
   ANS: Total number of keywords in C = 32
        Examples: * if= used to execute certain lines that are inside this if block if condition gets passed.
                  * else=if, the if block gets failed the corresponding else block below that if block gets executed.
                  * continue=used to skip a particular iteration in a loop.
                  * break=used to break a running loop.

2. Give the output of the below program
    #include <stdio.h>
//stdio.h is a header file used for input.output purpose.

void main()
{
    int a=8, b=5;
    
    printf("\n%d %d",a--,--b);    // 8 4
    printf("\n%d %d",a--,--b);    // 7 3
    printf("\n%d %d",a--,--b);    // 6 2
    printf("\n%d %d",a--,++b);    // 5 3
    printf("\n%d %d",a--,--b);    // 4 2
}

   ANS: 8 4
        7 3
        6 2
        5 3
        4 2

3. Write a simple modular program with Formatted / Un formatted Functions

   ANS: Example for formatted function
        #include<stdio.h>
        int main()
           {
             int a = 10;
             char c='K';
             printf("%d",a);
             printf("\n%c",c);
             return 0;
           }

        Example for unformatted function
        #include<stdio.h>
        int main(){
             char str[50];
             printf("\nEnter the string to be printed: ");
             gets(str);
             puts(str);
             return 0;
        }
       

