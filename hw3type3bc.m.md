%% Ben Hogan ENGS 105 W18 HW 2
% Use N=80, now using type 3 BC
clear;clc
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% Part A:
% - Show irrespective of t or theta, same steady state is reached
% - Compare time stepping results with prior direct solver
% - Make a map of steady state
N=40;
[dr,dtheta,r,theta,r2d,theta2d,x,y,x2d,y2d ] = generate_map( N );
[A,B]=constructAandBtype3( N );
% 
% U_direct=A\B;
% figure(1)
% pcolor(flip(x2d),flip(y2d),flip(reshape(U_direct,N,N)'));
% hold on;
% contour(flip(x2d),flip(y2d),flip(reshape(U_direct,N,N)'));
% colorbar('location','eastoutside')
% title('Corrected results from HW 1b, Type III BC at top, N=80');

% select points of interest to study
% start with center point
center=N^2*[.5]-N/2;
% go out one point and in one point, half distance to edges. Each row is N
% in length, so go in and out N/4 nodes
center_in=center-N/4;center_out=center+N/4;
% go up and down half way from center. From center, we are N^2/2 from next
% line of constant theta, and N rows to the edge.
center_up=center+N*(N/4);center_down=center-N*(N/4);
points_of_interest=[center center_in center_out center_up center_down];
p=points_of_interest;
for i=1:length(p);
plot(x(p(i)),y(p(i)),'ok');
end;

%%
% U_l+1 * (1-{r}*dr^2*theta*A)=(1+{r}dr^2*(1-theta)*A)*U_l - {r}*dr^2*B)
% Start with steady state conditions
% U=zeros(N^2,1);
% R=10;Theta=0.6;
% %U=U+B*(R)*(dr^2);
% U=U+B;
% % ssi=100; % steady state iterations
% tol=1e-5;i=1;diff=[];
% % for i=1:ssi-1; 
% while 1;
% U(:,i+1)=linsolve((eye(N^2)-(R*(dr^2)*Theta*A)),((eye(N^2)+R*(dr^2)*(1-Theta)*A)*U(:,i)-R*(dr^2)*B));
% diff(i)=norm(U(:,i+1)-U(:,i),1);
% if diff(i) < tol
%     break
% end
% if i>250
%     break
% end;
% i=i+1;
% end;
% itr=i-1;

% figure(2)
% pcolor(flip(x2d),flip(y2d),flip(reshape(U(:,itr),N,N)'));
% hold on;
% contour(flip(x2d),flip(y2d),flip(reshape(U(:,itr),N,N)'));
% colorbar('location','eastoutside')
% title(['Type III BC at top, N=80, theta=' num2str(Theta) ',r=' num2str(R) ', iterations=' num2str(itr)]);
% for i=1:length(p);
% plot(x(p(i)),y(p(i)),'ok');
% end;
% 
% figure(3)
% loglog(diff);
% title('Convergence');xlabel('iterations');ylabel('norm( U^{k+1} - U^{k} )');
% grid on;
% dt=(dr^2)*R;
% figure(4)
% for i=1:length(p)
% plot(dt*[1:itr+2],U(p(i),:));hold on;
% [tau,j,value]=time_constant(U(p(i),:),dr^2*R);
% if max(U(p(i),:))>0;
% plot(tau,value,'ok');
% else;
% plot(tau,-value,'ok');
% end
% time_constants(i)=tau;
% end
% ylabel('U');xlabel('time');
% title(['time constants=' num2str(time_constants)]);
% hold off;




%%%%%%%%%%%%%%%%%%%%%%%%%%


%%
% U_l+1 * (1-{r}*dr^2*theta*A)=(1+{r}dr^2*(1-theta)*A)*U_l - {r}*dr^2*B)
% Start with steady state conditions
THETA=[0 0 0.3 0.3];
RR=[0.25 0.60 0.75 1.50];
for k=1:4
U=zeros(N^2,1);
R=RR(k);Theta=THETA(k);
U=U+B;
tol=1e-5;i=1;diff=[];
while 1;
U(:,i+1)=linsolve((eye(N^2)-(R*(dr^2)*Theta*A)),((eye(N^2)+R*(dr^2)*(1-Theta)*A)*U(:,i)-R*(dr^2)*B));
diff(i)=norm(U(:,i+1)-U(:,i),1);
if diff(i) < tol
    break
end
if i>500;break;end;
i=i+1;
end;
UU(:,:,k)=U(:,:);
itr(k)=i-1;
Diff(:,k)=diff(:);
% 
% figure(2*k+1)
% pcolor(flip(x2d),flip(y2d),flip(reshape(U(:,itr),N,N)'));
% hold on;
% contour(flip(x2d),flip(y2d),flip(reshape(U(:,itr),N,N)'));
% colorbar('location','eastoutside')
% title(['Type I BC at top, N=80, theta=' num2str(Theta) ',r=' num2str(R) ', iterations=' num2str(itr)]);
% for i=1:length(p);
% plot(x(p(i)),y(p(i)),'ok');
% end;
% 
% figure(k^2+k)
% loglog(diff);
% title(['Convergence, theta=' num2str(Theta) ',r=' num2str(R) ', iterations=' num2str(itr)]);
% xlabel('iterations');ylabel('norm( U^{k+1} - U^{k} )');
% grid on;
% 
% figure(k^3+k)
% for i=1:length(p)
% plot(dt*[1:itr+2],U(p(i),:));hold on;
% end
% ylabel('U');xlabel('time');
% title(['Sample point values,theta=' num2str(Theta) ',r=' num2str(R) ', iterations=' num2str(itr)]);
% hold off;

end;
save hw3bc3.mat





figure(k)
pcolor(flip(x2d),flip(y2d),flip(reshape(UU(:,itr(k),k),N,N)'));
hold on;
contour(flip(x2d),flip(y2d),flip(reshape(UU(:,itr(k),k),N,N)'));
colorbar('location','eastoutside')
title(['Type III BC at top, N=80, theta=' num2str(THETA(k)) ',r=' num2str(RR(k)) ', iterations=' num2str(itr(k))]);
for i=1:length(p);
plot(x(p(i)),y(p(i)),'ok');
end;

figure(k+1)
semilogy(Diff(:,k));
title(['Convergence, theta=' num2str(THETA(k)) ',r=' num2str(RR(k)) ', iterations=' num2str(itr(k))]);
xlabel('iterations');ylabel('norm( U^{k+1} - U^{k} )');
grid on;

dt=RR(k)*dr^2;
figure(k+2)
for i=1:length(p)
plot(dt*[1:itr(k)+2],UU(p(i),:,k));hold on;
end
ylabel('U');xlabel('time');
title(['Sample point values,theta=' num2str(THETA(k)) ',r=' num2str(RR(k)) ', iterations=' num2str(itr(k))]);
hold off;
