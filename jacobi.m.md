**  function [ x,itr,rho ] = jacobi( A,B,N )
* tol=1e-5; itr=0;
* b=B;
* n=N^2;
* normVal=Inf;
* x=zeros(N^2,1);
* xold=x;
* while normVal>tol
*     xoldold=xold;
*     xold=x;
*     for i=1:n
*         sigma=0;
*         for j=1:n
*             if j~=i
*                 sigma=sigma+A(i,j)*x(j);
*             end
*         end
*         x(i)=(1/A(i,i))*(b(i)-sigma);
*     end
*     itr=itr+1;
*     normVal=norm((xold-x))/norm(x);
*     if itr>=3;
*     rho=norm(x-xold)/norm(xold-xoldold)
*     end
* end



* end

