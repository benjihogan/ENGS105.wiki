* %% Benjamin Hogan ENGS 105 W18
* %% homework 2 part 2
* NN=[10 20 40 80];
* AAA=[0.01 1 10]; % low, middle, high values of A
* k=1;

* %         omegaa=[1:0.1:2];
* %         A=constructA(1,5);
* %         B=constructB(5);
* %         for i=1:length(omegaa)
* %         omega=omegaa(i);
* %         [U_SOR,SOR_itr]=SOR(A,B,5,omega);
* %         interations(i)=SOR_itr
* %         end
* %         [min_itr,index]=min(iterations);
* %         optimal_omega=omegaa(index);
*        optimal_omega=1.4; 

*         A_exactAlow=constructA(0.01,160);
*         A_exactAmiddle=constructA(1,160);
*         A_exactAhigh=constructA(10,160);
*         B_exact=constructB(160);
*         U_exactAlow=A_exactAlow\B_exact;
*         U_exactAmiddle=A_exactAmiddle\B_exact;
*         U_exactAhigh=A_exactAhigh\B_exact;
*         U_exactAlow=reshape(U_exactAlow,160,160);
*         U_exactAmiddle=reshape(U_exactAmiddle,160,160);
*         U_exactAhigh=reshape(U_exactAhigh,160,160);

*     
* for i=1:length(NN);
*     N=NN(i);

*     for j=1:length(AAA);
*         AA=AAA(j);
*         A=constructA(AA,N);
*         B=constructB(N);
*         [U_jacobi,jacobi_itr(i,j),rhoj(i,j)]=jacobi(A,B,N);
*         [U_GS,GS_itr(i,j),rhogs(i,j)]=GS(A,B,N);
*         [U_SOR,SOR_itr(i,j),rhosor(i,j)]=SOR(A,B,N,optimal_omega);

*     if AA == 0.01;
*         U_correct=U_exactAlow;
*             if AA == 1;
*                 U_correct=U_exactAmiddle;
*                     if AA == 10;
*                         U_correct=U_exactAhigh;
*                     end
*             end
*     end
*     for i=1:N;
*         for j=1:N;
*             U_correct1(i,j)=U_correct((160/N)*(j-1)+1,(160/N)*(i-1)+1);
*         end
*     end
*         error_jacobi(i,j)=sqrt(sum(sum(abs(U_correct1-reshape(U_jacobi,N,N))).^2)/(N^2));
*         error_GS(i,j)=sqrt(sum(sum(abs(U_correct1-reshape(U_GS,N,N)).^2)/(N^2)));
*         error_SOR(i,j)=sqrt(sum(sum(abs(U_correct1-reshape(U_SOR,N,N))).^2)/(N^2));

* %             k=k+1;
*         
*     end
* end

* save('hw2 workspace.mat');









* % 
* % NN=[10 20 40 80];
* % AAA=[0.01 1 10]; 
* % w=optimal_omega;
* % for i=1:length(NN); 
* %     N=NN(i);
* %     for j=1:length(AAA);
* %         AA=AAA(j);
* %         A=constructA(AA,N);
* %         C=tril(A,-1);E=triu(A,1);
* %         D=zeros(N^2,N^2);
* %         for k=1:N^2;
* %             D(k,k)=A(k,k);
* %         end
* %     Gj(i,j)=max(max(abs(-inv(D)*(C+E))));% evaluation of spectral radius for Jacobi method
* %     Ggs(i,j)=max(max(abs(-inv(C+D)*E)));% spectral radius gauss seidel
* %     Gsor(i,j)=max(max(abs(-inv(w*C+D)*((1-w)*D-w*E)))); % spectral radius of SOR
* %   end
* % end
* % 
* % 
* figure(10)
* subplot(2,1,1);
* plot(NN,rhoj(1:4,1),'-o');
* xlabel('N');ylabel('spectral radius');legend('spectral radius of Jacobi method, A=0.01')
* subplot(2,1,2);
* plot(NN,[rhoj(10,2),rhoj(20,2),rhoj(40,2),rhoj(80,2)],'-o');
* xlabel('N');ylabel('spectral radius');legend('spectral radius of Jacobi method, A=1')


* figure(11);
* subplot(3,1,1);
* plot(NN,jacobi_itr(1:4,1),'-o');
* xlabel('N');ylabel('iterations');legend('iterations to converge Jacobi method, A=0.01')
* subplot(3,1,2);
* plot(NN,[jacobi_itr(10,2),jacobi_itr(20,2),jacobi_itr(40,2),jacobi_itr(80,2)],'-o');
* xlabel('N');ylabel('iterations');legend('iterations to converge Jacobi method, A=1')
* subplot(3,1,3);
* plot(NN,[jacobi_itr(10,3),jacobi_itr(20,3),jacobi_itr(40,3),jacobi_itr(80,3)],'-o');
* xlabel('N');ylabel('iterations');legend('iterations to converge Jacobi method, A=10')

* figure(12)
* subplot(2,1,1);
* plot(NN,rhogs(1:4,1),'-o');
* xlabel('N');ylabel('spectral radius');legend('spectral radius of GS method, A=0.01')
* subplot(2,1,2);
* plot(NN,[rhogs(10,2),rhogs(20,2),rhogs(40,2),rhogs(80,2)],'-o');
* xlabel('N');ylabel('spectral radius');legend('spectral radius of GS method, A=1')


* figure(13);
* subplot(3,1,1);
* plot(NN,GS_itr(1:4,1),'-o');
* xlabel('N');ylabel('iterations');legend('iterations to converge GS method, A=0.01')
* subplot(3,1,2);
* plot(NN,[GS_itr(10,2),GS_itr(20,2),GS_itr(40,2),GS_itr(80,2)],'-o');
* xlabel('N');ylabel('iterations');legend('iterations to converge GS method, A=1')
* subplot(3,1,3);
* plot(NN,[GS_itr(10,3),GS_itr(20,3),GS_itr(40,3),GS_itr(80,3)],'-o');
* xlabel('N');ylabel('iterations');legend('iterations to converge GS method, A=10')

* figure(14)
* subplot(2,1,1);
* plot(NN,rhosor(1:4,1),'-o');
* xlabel('N');ylabel('spectral radius');legend('spectral radius of SOR method, A=0.01')
* subplot(2,1,2);
* plot(NN,[rhosor(10,2),rhosor(20,2),rhosor(40,2),rhosor(80,2)],'-o');
* xlabel('N');ylabel('spectral radius');legend('spectral radius of SOR method, A=1')


* figure(15);
* subplot(3,1,1);
* plot(NN,SOR_itr(1:4,1),'-o');
* xlabel('N');ylabel('iterations');legend('iterations to converge SOR method, A=0.01')
* subplot(3,1,2);
* plot(NN,[SOR_itr(10,2),SOR_itr(20,2),SOR_itr(40,2),SOR_itr(80,2)],'-o');
* xlabel('N');ylabel('iterations');legend('iterations to converge SOR method, A=1')
* subplot(3,1,3);
* plot(NN,[SOR_itr(10,3),SOR_itr(20,3),SOR_itr(40,3),SOR_itr(80,3)],'-o');
* xlabel('N');ylabel('iterations');legend('iterations to converge SOR method, A=10')