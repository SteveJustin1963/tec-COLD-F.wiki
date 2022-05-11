### decay
-ln(2)/λ=t

Where: 
λ is the decay constant 
t is the time period 
ln is the natural logarithm
```

  */! write c program for the above plot output from t=0 to t=100


#include<stdio.h>
#include<math.h>

int main()
{
    float t,y;
    float lambda=0.5;
    FILE *fp;
    fp=fopen("exponential.dat","w");
    for(t=0;t<=100;t++)
    {
        y=exp(-lambda*t);
        fprintf(fp,"%f\t%f\n",t,y);
    }
    fclose(fp);
    return 0;
}
```
