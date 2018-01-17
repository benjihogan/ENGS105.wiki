%% Ben Hogan
%% ENGS 105 W18 HW 1
clear;clc;
p=1;
for N=5:10:170; % change this to vary nodes
% Map of node numbers k=1:N^2, done on paper

% Make geometric arrays x(k), y(k), r(k) and theta(k)

% map r(k)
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

% map x
for i=1:N^2
    x(i)=r(i)*cos(theta(i));
end

% map y
for i=1:N^2
    y(i)=r(i)*sin(theta(i));
end

% save x_data.out x -ASCII;
% save y_data.out y -ASCII;
% save r_data.out r -ASCII;
% save theta_data.out theta -ASCII;

% plot 2D contours
for n=1:N
    for i=1:n
        for j=1:n
            r2d(j,i)=r(i);
        end
    end
end

theta2d=zeros(n,n);
for n=1:N;
    for i=1:n
            theta2d(i,:)=theta(n*i);
    end
end
% theta2d=flip(theta2d);

for i=1:N
    for j=1:N;
        x2d(i,j)=r2d(i,j)*cos(theta2d(i,j));
    end
end


for i=1:N
    for j=1:N;
        y2d(i,j)=r2d(i,j)*sin(theta2d(i,j));
    end
 end
% 
% figure(1)
% pcolor(x2d,y2d,r2d);
% contour(x2d,y2d,r2d);
% colorbar('location','southoutside');
% title('R(x,y)');
% xlabel('x'),ylabel('y');
% figure(2)
% pcolor(x2d,y2d,theta2d);
% contour(x2d,y2d,theta2d);
% colorbar('location','southoutside');
% title('\theta(x,y)')
% xlabel('x'),ylabel('y');

%% create matrix to solve
A=zeros(N^2,N^2);
for i=1:N^2
        A(i,i)=-2*(1+((dr/dtheta)^2)/(r(i)^2));
end
for i=1:N^2-1
    A(i,i+1)=1+dr/(2*(r(i)));
end
for i=2:N^2
    A(i,i-1)=1-dr/(2*(r(i)));
end

for i=N:N:N^2-N;
    A(i,i+1)=0;
end
for i=N:N:N^2-N;
    A(i+1,i+2)=2;
end
for i=N:N:N^2-N;
    A(i+1,i)=0;
end

for i=1:N^2-N
A(i,i+N)=((dr/dtheta)^2)/(r(i)^2);
if i<N;
    A(i,i+N)=A(i,i+N)*2;
end
end

for i=N+1:N^2;
    A(i,i-N)=((dr/dtheta)^2)/(r(i)^2);
end



B=zeros(N^2,1);
for i=1:N
    B(i*N,1)=cos(3*theta(i*N));
end
A=round(A,6);
B=round(B,6);
U_direct=A\B;
%% plot solution U
U2d=reshape(U_direct,N,N)';
% figure(3)
% pcolor(x2d,y2d,U2d);
% hold on;
% contour(x2d,y2d,U2d);
% colorbar('location','eastoutside')
% title(' Numerical Solution U to Laplace Equation, N=165');
% xlabel('x'),ylabel('y')
% hold off

 %% plot current vector i/sigma = -del U
% figure(4)
% [dx,dy]=gradient(U2d);
% quiver(x2d,y2d,dx,dy);
% title('Numerical solution to current vector, N=10')

%% compare analytic solution by calculating and plotting 2d error map
a=0.1;
Uexact=@(r,theta) -((r^3+a^(6)*r^-3)/(1+a^3))*cos(3*theta); 

for i=1:N;
    for j=1:N;
        U_analytic(i,j)=Uexact(r2d(i,j),theta2d(i,j));
    end
end

% figure(5)
% pcolor(x2d,y2d,U_analytic);
% hold on;
% contour(x2d,y2d,U_analytic);
% colorbar('location','eastoutside')
% title('Exact solution U to Laplace Equation, N=165');
% xlabel('x'),ylabel('y')
% hold off
U2d=round(U2d,6);
% error:
error=abs(U_analytic-U2d);
% figure(6)
% pcolor(x2d,y2d,error);
% hold on;
% contour(x2d,y2d,error);
% colorbar('location','eastoutside')
% title('Error between numerical & analytical solution to Laplace Equation, N=165');
% xlabel('x'),ylabel('y')
% hold off

%% calculate error at each step
error_step(p)=sqrt(sum(sum(error.^2))/(N^2));
DR(p)=dr;
p=p+1;
end
figure(7)
loglog(5:10:170,error_step)
xlabel('log(N)');ylabel('Log (RMS error)');title('Error trend in solution');
grid on
figure(8)
loglog(DR,error_step,'o-');
xlabel('log(dr)');ylabel('Log (RMS error)');title('Error trend in solution');
grid on
save('hw1 workspace.mat');

