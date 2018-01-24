* function [ B ] = constructB( N )
* B=zeros(N^2,1);
* dtheta=(pi/2)/(N-1);
* for k=1:N;
*     theta(k)=0;
* end
* for M=1:N-1;
* for k=M*N+1:N*(M+1);
*     theta(k)=dtheta*M;
* end
* end
* for i=1:N
*     B(i*N,1)=cos(3*theta(i*N));
* end



* end

