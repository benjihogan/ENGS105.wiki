* function [ A ] = constructA( AA,N )
* dr=(1-0.1)/(N-1);
* r(1)=0.1;
* for k=1:N;
*     r(k)=0.1+dr*(k-1);
* end;
* k=N+1;
* while k<=N^2;
* r(k)=r(k-N);
* k=k+1;
* end;

* % map theta(k)
* dtheta=(pi/2)/(N-1);
* for k=1:N;
*     theta(k)=0;
* end
* for M=1:N-1;
* for k=M*N+1:N*(M+1);
*     theta(k)=dtheta*M;
* end
* end

* % map x
* for i=1:N^2
*     x(i)=r(i)*cos(theta(i));
* end

* % map y
* for i=1:N^2
*     y(i)=r(i)*sin(theta(i));
* end

* % save x_data.out x -ASCII;
* % save y_data.out y -ASCII;
* % save r_data.out r -ASCII;
* % save theta_data.out theta -ASCII;

* % plot 2D contours
* for n=1:N
*     for i=1:n
*         for j=1:n
*             r2d(j,i)=r(i);
*         end
*     end
* end

* theta2d=zeros(n,n);
* for n=1:N;
*     for i=1:n
*             theta2d(i,:)=theta(n*i);
*     end
* end

* for i=1:N
*     for j=1:N;
*         x2d(i,j)=r2d(i,j)*cos(theta2d(i,j));
*     end
* end


* for i=1:N
*     for j=1:N;
*         y2d(i,j)=r2d(i,j)*sin(theta2d(i,j));
*     end
*  end
* % 
* % figure(1)
* % pcolor(x2d,y2d,r2d);
* % contour(x2d,y2d,r2d);
* % colorbar('location','southoutside');
* % title('R(x,y)');
* % xlabel('x'),ylabel('y');
* % figure(2)
* % pcolor(x2d,y2d,theta2d);
* % contour(x2d,y2d,theta2d);
* % colorbar('location','southoutside');
* % title('\theta(x,y)')
* % xlabel('x'),ylabel('y');

* %% create matrix to solve
* A=zeros(N^2,N^2);
* for i=1:N^2
*         A(i,i)=-2*(1+((dr/dtheta)^2)/(r(i)^2));
* end
* for i=1:N^2-1
*     A(i,i+1)=1+dr/(2*(r(i)));
* end
* for i=2:N^2
*     A(i,i-1)=1-dr/(2*(r(i)));
* end

* %% hw 2 modifications
* for i=1:N^2-N
* A(i,i+N)=((dr/dtheta)^2)/(r(i)^2);
* if i<N;
*     A(i,i+N)=A(i,i+N)*2;
* end
* end

* for i=N+1:N^2;
*     A(i,i-N)=((dr/dtheta)^2)/(r(i)^2);
* end

* A(N^2,N^2-1)=0;
* for i=N^2-N+1:N^2
*     A(i,i)=-2/(r(i)^2)+dr^2/(r(i)^2*dtheta^2)+2*dtheta*AA;
* end
* A(N^2,N^2)=1;
* for i=N:N:N^2-N;
*     A(i,i+1)=0;
*     A(i,i-1)=0;
*     A(i,i)=1;
*     A(i+1,i+2)=2;
* end
* for i=N:N:N^2-N;
*     A(i,i+N)=0;
* end
* for i=2*N:N:N^2;
*     A(i,i-N)=0;
* end
* for i=N:N:N^2-N;
*     A(i+1,i)=0;
* end


* end

