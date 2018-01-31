function [ A,B ] = constructAandBtype3( N )
dr=(1-0.1)/(N-1);
r(1)=0.1;
for k=1:N;
    r(k)=0.1+dr*(k-1);
end;
k=N+1;
while k<=N^2;
r(k)=r(k-N);
k=k+1;
end;

% map theta(k)
dtheta=(pi/2)/(N-1);
for k=1:N;
    theta(k)=0;
end
for M=1:N-1;
for k=M*N+1:N*(M+1);
    theta(k)=dtheta*M;
end
end


%% create matrix to solve, populate with general interior molecule
A=zeros(N^2,N^2);beta=(dr^2)/(dtheta^2);
for i=1:N^2
    A(i,i)=-(2/(dr^2))*(1+beta/(r(i)^2));
end
for i=1:N^2-1
    A(i+1,i)=(1/(dr^2))*(1-dr/(2*r(i+1)));
    A(i,i+1)=(1/(dr^2))*(1+dr/(2*r(i)));
end
for i=1:N^2-N;
    A(i,i+N)=1/((r(i)^2)*(dtheta^2));
end
for i=1+N:N^2;
    A(i,i-N)=1/((r(i)^2)*(dtheta^2));
end;
%% Now, fix for boundary nodes
% At bottom, we fold over PDE, thus fold molecule down to up
for i=1:N;
    A(i,i+N)=2*A(i,i+N);
end;

% At inner edge (R=0.1) we fold over molecule left to right
for i=1:N:N^2;
    A(i,i+1)=2/(dr^2);
end;
% At top (theta=pi/2), we fold over molecule
for i=N^2-N+1:N^2;
    A(i,i-N)=2*A(i,i-N);
    A(i,i)=A(i,i)+2*dtheta*beta/(dr^2);
end;
% At outer edge (R=1), we do not apply PDE.
for i=N:N:N^2;
    A(i,:)=0;
    A(i,i)=1;
end;
for i=N:N:N^2-N;
    A(i+1,i)=0;
end;
%% Compute B, our boundary conditions
B=zeros(N^2,1);
for i=N:N:N^2;
    B(i)=-cos(3*theta(i));
end;


    



