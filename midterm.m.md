* % Benjamin Hogan Midterm ENGS 105 W18
* %% Part C
* clear;clc
* L=10;
* D=0.5;
* h=0.1;
* dt=0.05;
* x0=5;
* sigma=0.1;
* r=D*dt/(h^2);

*  rr=[100 10 1 0.1 0.01];
*  for m=1:length(rr);
*      r=rr(m)
* % % % 
* % analytical_amplification_factor=@(sigmah) exp(-r*(sigmah));
* % 
* % figure(1)
* % r=2;
* % numerical_amplification_factor=@(sigmah) 1-4*r*(1-cos(sigmah))
* % fplot(numerical_amplification_factor,[0,20]/(2*pi));hold on;
* % r=1;
* % numerical_amplification_factor=@(sigmah) 1-4*r*(1-cos(sigmah))
* % fplot(numerical_amplification_factor,[0,20]/(2*pi))
* % r=0.5;
* % numerical_amplification_factor=@(sigmah) 1-4*r*(1-cos(sigmah))
* % fplot(numerical_amplification_factor,[0,20]/(2*pi))
* % r=0.25
* % numerical_amplification_factor=@(sigmah) 1-4*r*(1-cos(sigmah))
* % fplot(numerical_amplification_factor,[0,20]/(2*pi))
* % r=0.125
* % numerical_amplification_factor=@(sigmah) 1-4*r*(1-cos(sigmah))
* % fplot(numerical_amplification_factor,[0,20]/(2*pi))
* % r=0.125/2
* % numerical_amplification_factor=@(sigmah) 1-4*r*(1-cos(sigmah))
* % fplot(numerical_amplification_factor,[0,20]/(2*pi))
* % fplot(analytical_amplification_factor,[0,20]);
* % axis([0 5 -1 1]);
* % title('numerical amplification factor and varying \sigmah')
* % ylabel('\gamma_{0}');xlabel('h/L');
* % legend('r=2','r=1','r=1/2','r=1/4','r=1/8','r=1/16','\gamma analytical','location','SW');
* % 
* % figure(2)
* % r=2;
* % numerical_amplification_factor=@(sigmah) 1-4*r*(1-cos(sigmah))
* % fplot(numerical_amplification_factor,[0,20]/(2*pi));hold on;
* % r=1;
* % numerical_amplification_factor=@(sigmah) 1-4*r*(1-cos(sigmah))
* % fplot(numerical_amplification_factor,[0,20]/(2*pi))
* % r=0.5;
* % numerical_amplification_factor=@(sigmah) 1-4*r*(1-cos(sigmah))
* % fplot(numerical_amplification_factor,[0,20]/(2*pi))
* % fplot(analytical_amplification_factor,[0,20]);
* % title('numerical amplification factor and varying \sigmah')
* % ylabel('\gamma_{0}');xlabel('h/L');
* % legend('r=2','r=1','r=1/2','\gamma analytical','location','SE');
* % axis([0 5 -1 1]);
* % 
* % figure(3);
* % r=0.25
* % numerical_amplification_factor=@(sigmah) 1-4*r*(1-cos(sigmah));
* % fplot(numerical_amplification_factor,[0,20]/(2*pi));hold on;
* % r=0.125;
* % numerical_amplification_factor=@(sigmah) 1-4*r*(1-cos(sigmah));
* % fplot(numerical_amplification_factor,[0,20]/(2*pi));
* % r=0.125/2;
* % numerical_amplification_factor=@(sigmah) 1-4*r*(1-cos(sigmah));
* % fplot(numerical_amplification_factor,[0,20]/(2*pi));
* % fplot(analytical_amplification_factor,[0,20]);
* % title('numerical amplification factor and varying \sigmah')
* % ylabel('\gamma_{0}');xlabel('h/L');
* % legend('r=1/4','r=1/8','r=1/16','\gamma analytical','location','SW');
* % axis([0 5 -1 1]);
* % 
* % figure(4)
* % tau=@(sigmah) ((1-4*r*(1-cos(sigmah)))^(1/(r*(sigmah^2))))/exp(-1);
* % fplot(tau,[0,20]/(2*pi))
* % title('Propogation constant, or \gamma/\gamma_{0}');
* % xlabel('h/L');ylabel('\gamma/\gamma_{0}');
* % axis([0 5 0 2])
* %% Part D 

* N=L/h; % number of nodes
* time=30; % time*dt time steps

* A=zeros(N*3,N*3);
* for n=1:N*3;
*     A(n,n)=3+4*r;
*    if n>1
*     A(n,n-1)=-2*r;
*    end
*     if n<N*3
*     A(n,n+1)=-2*r;
*     end
* end;
* for n=2*N+1:N*3
* A(n,n-N)=-4;
* A(n,n-2*N)=1;
* end;

* % Boundary conditions
* for n=1:N:N*3
*     A(n,:)=0;
*     A(n,n)=1;
* end
* for n=N:N:N*3;
*     A(n,:)=0;
*     A(n,n)=1;
* end
* for n=1:2*N;
*     A(n,:)=0;
*     A(n,n)=1;
* end

* % initial conditions

* for n=1:N;
*     ui(n)=exp(-((n*h-x0)^2)/(2*(sigma^2)));
* end;
* ui1=ui;
* ui2=ui;
* % need to self start
* B=zeros(N*3,1);
* B(1:N)=ui1;
* B(N+1:2*N)=ui2;

* solution=A\B;
* U(:,1)=solution(N*2+1:3*N);
* ui2=U(:,1);

* B=zeros(N*3,1);
* B(1:N)=ui1;
* B(N+1:2*N)=ui2;

* solution=A\B;
* U(:,2)=solution(N*2+1:3*N);
* ui1=U(:,1);
* ui2=U(:,2);

* for i=3:100
*     B=zeros(N*3,1);
*     B(1:N)=ui1;
*     B(N+1:2*N)=ui2;
*     solution=A\B;
*     U(:,i)=solution(N*2+1:3*N);
*     ui1=U(:,i-1);
*     ui2=U(:,i);
* end;


* acc(m,:)=U(:,50)
* % figure(1)
* % for i=1:100
* %     plot(h*[1:100],U(:,i));
* %     title('diffusion simulation');
* %     ylabel('U');xlabel('x');
* %     axis([0 10 0 1]);
* %     F(i)=getframe(gcf)
* % end
* % myVideo=VideoWriter('10.avi');
* % open(myVideo)
* % writeVideo(myVideo,F)
* % close(myVideo)

* % [X,Y]=meshgrid(1:100,1:100);
* % Z=U;
* % figure(m)
* % surf(X,Y,Z)
* % title(['r=' num2str(rr(m))]) 
* end 
* for m=1:4
*     gamma(m)=acc(m,15)-acc(m+1,15);
* end;
* figure(11)
* semilogy(gamma,'o-');
* title('increasing \gamma_0 with r')
* xlabel('r');ylabel('\gamma_0');
* legend('r=0.01,0.1,1,10,100');
* % 
* % % figure(9)
* % for m=1:length(rr)
* % plot(gamma(m,:));hold on;
* % end
* % 
* % title('numerical amplification factor \gamma_{0}');
* % legend('r=1/4','r=1/2','r=1','r=2','r=2.5');
* % ylabel('\gamma_{0}');xlabel('nodes');
* % 

