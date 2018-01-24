* function [ x,count,rho ] = SOR(A,B,N,omega)
* tol=1e-5;b=B;A;x0=zeros(N^2,1);
* %function [x,i] = sor(A,b,x0,tol,omega)
* [m,n] = size(A);
* D = diag(diag(A));
* U = triu(A-D);
* L = tril(A-D);
* count = 1;
* xtable = x0;
* w = omega;
* if size(b) ~= size(x0)
*     error('The given approximation vector does not match the x vector size');
* elseif m~=n
*     error('The given coefficient matrix is not a square');
* else
*     xnew = (inv(D+w*L))*(((1-w)*D-w*U)*x0 +w*b);
*     RelError = (abs(xnew-x0))/(abs(xnew));
*     RelErrorCol = max(max(RelError));
*     while RelErrorCol>tol
*         xnew = (inv(D+w*L))*(((1-w)*D-w*U)*x0 +w*b);
*         RelError = (abs(xnew-x0))/(abs(xnew));
*         RelErrorCol = max(max(RelError));
*         if count>3
*         rho=norm(P(count,:)-P(count-1,:))/norm(P(count-1,:)-P(count-2,:));
*         end
*         x0 = xnew;
*         count = count+1;
*         P(count,:)=xnew;
*         xtable = [xtable, xnew];
*     end
*     disp(xtable);
*     x = xnew;
*     i = count;
* end