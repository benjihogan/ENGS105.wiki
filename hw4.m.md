%% Benjamin Hogan ENGS 105 W18 Homework 4
clear;clc
N=28; % number of elements
A=zeros(N,N);

tijk=[1 2 1 6 1
2 6 7 2 1
3 2 7 8 1
4 8 3 2 1
5 3 8 4 1
6 8 9 4 1
7 4 9 10 1
8 10 5 4 1
9 6 11 12 1
10 12 7 6 1
11 7 12 8 1
12 12 13 8 1
13 8 13 14 1
14 14 9 8 1
15 10 9 14 1
16 15 10 14 1
17 12 11 16 1
18 17 12 16 1
19 12 17 18 1
20 18 13 12 1
21 13 18 14 1
22 18 19 14 1
23 17 21 18 1
24 18 21 22 1
25 22 23 18 1
26 18 23 19 1
27 19 23 20 1
28 14 19 20 1
29 15 14 20 1
30 20 23 24 1
31 23 27 24 1
32 27 23 26 1
33 27 26 28 1
34 23 25 26 1
35 25 23 22 1
36 16 21 17 1
37 21 25 22 1
38 25 28 26 1];   % triangle number, i node, j node, k node, ignore last column
t=tijk(:,1);i=tijk(:,2);j=tijk(:,3);k=tijk(:,4);
elem=tijk;
nodes=[1 0 0
2 0 1
3 0 2
4 0 3
5 0 4
6 2 0
7 2 1
8 2 2
9 2 3
10 2 4
11 4 0
12 4 1
13 4 2
14 4 3
15 4 4
16 6 0
17 6 1
18 6 2
19 6 3
20 6 4
21 7 1
22 7 2
23 7 3
24 7 3.9
25 8 2
26 8 3
27 8 3.65
28 9 3 ]; % node number, x coordinate, y coordinate
node=nodes(:,1);nodex=nodes(:,2);nodey=nodes(:,3);

for n=1:length(t)
    y1=nodey(i(n));
    y2=nodey(j(n));
    y3=nodey(k(n));
    x1=nodex(i(n));
    x2=nodex(j(n));
    x3=nodex(k(n));
    ii=i(n);
    jj=j(n);
    kk=k(n);
    dy1=y2-y3;
    dy2=y3-y1;
    dy3=y1-y2;
    dx1=x2-x3;
    dx2=x3-x1;
    dx3=x1-x2;
    area=.5*(x1*dy1+x2*dy2+x3*dy3);
    
    a(1,1)=-(dy1*dy1)/(4*area)-(dx1*dx1)/(4*area);
    a(1,2)=-(dy1*dy2)/(4*area)-(dx1*dx2)/(4*area);
    a(1,3)=-(dy1*dy3)/(4*area)-(dx1*dx3)/(4*area);
    a(2,1)=-(dy2*dy1)/(4*area)-(dx2*dx1)/(4*area);
    a(2,2)=-(dy2*dy2)/(4*area)-(dx2*dx2)/(4*area);
    a(2,3)=-(dy2*dy3)/(4*area)-(dx2*dx3)/(4*area);
    a(3,1)=-(dy3*dy1)/(4*area)-(dx3*dx1)/(4*area);
    a(3,2)=-(dy3*dy2)/(4*area)-(dx3*dx2)/(4*area);
    a(3,3)=-(dy3*dy3)/(4*area)-(dx3*dx3)/(4*area);
    
    A(ii,ii)=A(ii,ii)+a(1,1);
    A(ii,jj)=A(ii,jj)+a(1,2);
    A(ii,kk)=A(ii,kk)+a(1,3);
    A(jj,ii)=A(jj,ii)+a(2,1);
    A(jj,jj)=A(jj,jj)+a(2,2);
    A(jj,kk)=A(jj,kk)+a(2,3);
    A(kk,ii)=A(kk,ii)+a(3,1);
    A(kk,jj)=A(kk,jj)+a(3,2);
    A(kk,kk)=A(kk,kk)+a(3,3);
    
    
end
%% establish boundary conditions
B=zeros(N,1);
% at top boundary, solution is 1
top_nodes=[5,10,15,20,24,27,28];
for n=1:length(top_nodes);
    A(top_nodes(n),:)=0;
    A(top_nodes(n),top_nodes(n))=1;
    B(top_nodes(n))=1;
end;
bottom_nodes=[1,6,11,16];
for n=1:length(bottom_nodes)
    A(bottom_nodes(n),:)=0;
    A(bottom_nodes(n),bottom_nodes(n))=1;
    B(bottom_nodes(n))=0;
end;
left_nodes=[2,3,4];L=4;
for n=1:length(left_nodes);
    A(left_nodes(n),:)=0;
    A(left_nodes(n),left_nodes(n))=1;
    B(left_nodes(n))=nodey(left_nodes(n))/L;
end;

solution=A\B;

figure(1)
triplot([i,j,k],nodex,nodey); 
hold on
trisurf([i,j,k],nodex,nodey,solution,'FaceColor','interp');

% find velocity

for n=1:max(t);
    % Needed:
    y(1)=nodey(i(n));
    y(2)=nodey(j(n));
    y(3)=nodey(k(n));
    x(1)=nodex(i(n));
    x(2)=nodex(j(n));
    x(3)=nodex(k(n));
    dx(1)=x(2)-x(3);dx(2)=x(3)-x(1);dx(3)=x(1)-x(2);
    dy(1)=y(2)-y(3);dy(2)=y(3)-y(1);dy(3)=y(1)-y(2);
    area=0.5*sum(x.*dy);
    
    vx(n)=-solution(i(n))*dy(1)/(2*area)-solution(j(n))*dy(2)/(2*area)-solution(k(n))*dy(3)/(2*area);
    vy(n)=-solution(i(n))*dx(1)/(2*area)-solution(j(n))*dx(2)/(2*area)-solution(k(n))*dx(3)/(2*area);
    middle(n,1)=mean(x);
    middle(n,2)=mean(y);
end;
quiver(middle(:,1),middle(:,2),vy',vx','Linewidth',2,'Color',[0 0 0]);
title('Homogeneous Helmholtz Equation in half of a pipe');
xlabel('x');ylabel('y');

nodex2=nodey+6;nodey2=nodex-6;
triplot([i,j,k],nodex2,nodey2); 
hold on
trisurf([i,j,k],nodex2,nodey2,solution,'FaceColor','interp');
quiver(middle(:,2)+6,middle(:,1)-6,-vx',-vy','Linewidth',2,'Color',[0 0 0]);
alpha 0.5; colorbar;

%% part b, add a gate with length sqrt(2)

B=zeros(N,1);
% at top boundary, solution is 1
top_nodes=[5,10,15,20,24,27,28];
for n=1:length(top_nodes);
    A(top_nodes(n),:)=0;
    A(top_nodes(n),top_nodes(n))=1;
    B(top_nodes(n))=1;
end;
bottom_nodes=[1,6,11,16];
for n=1:length(bottom_nodes)
    A(bottom_nodes(n),:)=0;
    A(bottom_nodes(n),bottom_nodes(n))=1;
    B(bottom_nodes(n))=0;
end;
left_nodes=[2,3,4];L=4;
for n=1:length(left_nodes);
    A(left_nodes(n),:)=0;
    A(left_nodes(n),left_nodes(n))=1;
    B(left_nodes(n))=nodey(left_nodes(n))/L;
end;
gate_nodes=[28,25];
for n=1:length(gate_nodes);
    A(gate_nodes(n),:)=0;
    A(gate_nodes(n),gate_nodes(n))=1;
    B(gate_nodes(n))=1;
end;

solution=A\B;

figure(2)
triplot([i,j,k],nodex,nodey); 
hold on
trisurf([i,j,k],nodex,nodey,solution,'FaceColor','interp');

% find velocity

for n=1:max(t);
    % Needed:
    y(1)=nodey(i(n));
    y(2)=nodey(j(n));
    y(3)=nodey(k(n));
    x(1)=nodex(i(n));
    x(2)=nodex(j(n));
    x(3)=nodex(k(n));
    dx(1)=x(2)-x(3);dx(2)=x(3)-x(1);dx(3)=x(1)-x(2);
    dy(1)=y(2)-y(3);dy(2)=y(3)-y(1);dy(3)=y(1)-y(2);
    area=0.5*sum(x.*dy);
    
    vx(n)=-solution(i(n))*dy(1)/(2*area)-solution(j(n))*dy(2)/(2*area)-solution(k(n))*dy(3)/(2*area);
    vy(n)=-solution(i(n))*dx(1)/(2*area)-solution(j(n))*dx(2)/(2*area)-solution(k(n))*dx(3)/(2*area);
    middle(n,1)=mean(x);
    middle(n,2)=mean(y);
end;
quiver(middle(:,1),middle(:,2),vy',vx','Linewidth',2,'Color',[0 0 0]);
title('Homogeneous Helmholtz Equation in half of a pipe, with gate');

plot([9,8],[3,2],'Linewidth',5,'Color','Black')
xlabel('x');ylabel('y');

triplot([i,j,k],nodex2,nodey2); 
hold on
trisurf([i,j,k],nodex2,nodey2,solution,'FaceColor','interp');
quiver(middle(:,2)+6,middle(:,1)-6,-vx',-vy','Linewidth',2,'Color',[0 0 0]);
alpha 0.5; colorbar;
%% part c, gate is twice as long

B=zeros(N,1);
% at top boundary, solution is 1
top_nodes=[5,10,15,20,24,27,28];
for n=1:length(top_nodes);
    A(top_nodes(n),:)=0;
    A(top_nodes(n),top_nodes(n))=1;
    B(top_nodes(n))=1;
end;
bottom_nodes=[1,6,11,16];
for n=1:length(bottom_nodes)
    A(bottom_nodes(n),:)=0;
    A(bottom_nodes(n),bottom_nodes(n))=1;
    B(bottom_nodes(n))=0;
end;
left_nodes=[2,3,4];L=4;
for n=1:length(left_nodes);
    A(left_nodes(n),:)=0;
    A(left_nodes(n),left_nodes(n))=1;
    B(left_nodes(n))=nodey(left_nodes(n))/L;
end;
gate_nodes=[28,25,21];
for n=1:length(gate_nodes);
    A(gate_nodes(n),:)=0;
    A(gate_nodes(n),gate_nodes(n))=1;
    B(gate_nodes(n))=1;
end;

solution=A\B;

figure(3)
triplot([i,j,k],nodex,nodey); 
hold on
trisurf([i,j,k],nodex,nodey,solution,'FaceColor','interp');

% find velocity

for n=1:max(t);
    % Needed:
    y(1)=nodey(i(n));
    y(2)=nodey(j(n));
    y(3)=nodey(k(n));
    x(1)=nodex(i(n));
    x(2)=nodex(j(n));
    x(3)=nodex(k(n));
    dx(1)=x(2)-x(3);dx(2)=x(3)-x(1);dx(3)=x(1)-x(2);
    dy(1)=y(2)-y(3);dy(2)=y(3)-y(1);dy(3)=y(1)-y(2);
    area=0.5*sum(x.*dy);
    
    vx(n)=-solution(i(n))*dy(1)/(2*area)-solution(j(n))*dy(2)/(2*area)-solution(k(n))*dy(3)/(2*area);
    vy(n)=-solution(i(n))*dx(1)/(2*area)-solution(j(n))*dx(2)/(2*area)-solution(k(n))*dx(3)/(2*area);
    middle(n,1)=mean(x);
    middle(n,2)=mean(y);
end;
quiver(middle(:,1),middle(:,2),vy',vx','Linewidth',2,'Color',[0 0 0]);
title('Homogeneous Helmholtz Equation in half of a pipe, with long gate');

plot([9,7],[3,1],'Linewidth',5,'Color','Black')
xlabel('x');ylabel('y');

triplot([i,j,k],nodex2,nodey2); 
hold on
trisurf([i,j,k],nodex2,nodey2,solution,'FaceColor','interp');
quiver(middle(:,2)+6,middle(:,1)-6,-vx',-vy','Linewidth',2,'Color',[0 0 0]);
alpha 0.5; colorbar;
