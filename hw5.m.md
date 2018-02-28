% Ben Hogan ENGS 105 W18 Homework 5
clear;clc

%% Import data
nodes=importdata('npeltr4.dat');
element=importdata('epeltr4.dat');
boundary=importdata('bpeltr4.dat');
power=csvread('ppelt4.dat');
hr=power;
%% build bases
xnodes=nodes(:,2);
ynodes=nodes(:,3);
A=zeros(969,969);
B=zeros(969,1);

% coefficients
kappa=[0 0 0.210 0.642 0.436 0.561 0.515 0.642];
crho=[0 0 2.13 3.72 2.25 3.98 4.35 3.72]*(10^6);
m=[0 0 200 2001.4 0 0 1482.5 0];
% 1D gauss points over quadralateral grid space
Z=[-0.57735 0.57735 0.57735 -0.57735];
E=[-0.57735 -0.57735 0.57735 0.57735];

%% Build A matrix for solving

for i=1:length(element);
    if element(i,4)==element(i,5) % identify shape as triangle
        local_elements=(element(i,2:4));
        x=xnodes(local_elements);
        y=ynodes(local_elements);

        dy(1)=y(2)-y(3);
        dy(2)=y(3)-y(1);
        dy(3)=y(1)-y(2);
        dx(1)=x(2)-x(3);
        dx(2)=x(3)-x(1);
        dx(3)=x(1)-x(2);
        ae=.5*(x(1)*dy(1)+x(2)*dy(2)+x(3)*dy(3));
        k=kappa(element(i,6));
        mm=m(element(ii,6));
        
      
        for iii=1:3
            dpdx(iii)=dy(iii)/(2*ae);
            dpdy(iii)=-dx(iii)/(2*ae);
        end
        
        for iii=1:3
            for j=1:3
                if iii==j
                    Ae(iii,j)=-k*dpdx(iii)*dpdx(j)-k*dpdy(iii)*dpdy(j)-mm*ae/6;
                else
                    Ae(iii,j)=-k*dpdx(iii)*dpdx(j)-k*dpdy(iii)*dpdy(j)-mm*ae/12;
                end
            end
        end
       
        for iii=1:3;
            for j=1:3;
                A(local_elements(iii),local_elements(j))=...
                    A(local_elements(iii),local_elements(j))+Ae(iii,j);
            end
        end;
        
        for iii=1:3;
            B(local_elements(iii))=B(local_elements(iii))-power(local_elements(iii),3)*ae/3;
        end
        
    else % proceed with shape as a quadralateral       
        
        ae_s=zeros(4,4);
        bb=zeros(4,1);
        
        for ii=1:4;
        % get x,y coordinates
        local_elements=(element(i,2:5));
        x=xnodes(local_elements);
        y=ynodes(local_elements);
        xi=Z(ii);
        eta=E(ii);
        
        % build bases, common to all elemnts if gauss points are the same
        % in all elements
        phi(1)=(1-xi)*(1-eta)/4;
        phi(2)=(1+xi)*(1-eta)/4;
        phi(3)=(1+xi)*(1+eta)/4;
        phi(4)=(1-xi)*(1+eta)/4;
        dpz(1)=-(1-eta)/4;
        dpz(2)=(1-eta)/4;
        dpz(3)=(1+eta)/4;
        dpz(4)=-(1+eta)/4;
        dpe(1)=-(1-xi)/4;
        dpe(2)=-(1+xi)/4;
        dpe(3)=(1+xi)/4;
        dpe(4)=(1-xi)/4;
        
        % Build jacobian
        dxz=x(1)*dpz(1)+x(2)*dpz(2)+x(3)*dpz(3)+x(4)*dpz(4);
        dxe=x(1)*dpe(1)+x(2)*dpe(2)+x(3)*dpe(3)+x(4)*dpe(4);
        dyz=y(1)*dpz(1)+y(2)*dpz(2)+y(3)*dpz(3)+y(4)*dpz(4);
        dye=y(1)*dpe(1)+y(2)*dpe(2)+y(3)*dpe(3)+y(4)*dpe(4);
        
        dj=dxz*dye-dyz*dxe;
        
            % derivatives
            for iii=1:4;
                dpx(iii)=(dye*dpz(iii)-dyz*dpe(iii))/dj;
                dpy(iii)=(-dxe*dpz(iii)+dxz*dpe(iii))/dj;
            end
    
        % element matrix assembly
        % loop over all gauss points, 1:4
        k=0;mm=k;
            for iii=1:4;
                k=k+kappa(element(ii,6))*phi(iii);
                mm=mm+m(element(ii,6))*phi(iii);
            end
            
            for iii=1:4
                for j=1:4
                    ae_s(iii,j)=ae_s(iii,j)+dj*(-k*(dpx(iii)*dpx(j)+...
                        dpy(iii)*dpy(j))-mm*phi(iii)*phi(j));
                end
                bb(iii)=bb(iii)+dj*(-power(ii,3)*phi(iii));
            end
        end
        
        % direct assembly of [A]b from Gass point level
        for iii=1:4;
            for j=1:4;
                A(local_elements(iii),local_elements(j))=...
                    A(local_elements(iii),local_elements(j))+ae_s(iii,j);
            end
            B(local_elements(iii))=B(local_elements(iii))+bb(iii);
        end;
end
end
%% now create boundary condition column
        
b1=boundary(:,2);
b2=boundary(:,4);
b3=boundary(:,5);
h=boundary(:,6);
amb=boundary(:,7);                   
                    
for i=1:64
    x1=nodes(b1(i),2);
    y1=nodes(b1(i),3);
    x2=nodes(b2(i),2);
    y2=nodes(b2(i),3);
    x3=nodes(b3(i),2);
    y3=nodes(b3(i),3);
    length1=sqrt((x1-x2)^2+(y1-y2)^2);
    length2=sqrt((x1-x3)^2+(y1-y3)^2);
    A(b1(i),b1(i))=A(b1(i),b1(i))-h(i)*(length1+length2)/3;
    A(b1(i),b2(i))=A(b1(i),b2(i))-h(i)*(length1)/6;
    A(b1(i),b3(i))=A(b1(i),b3(i))-h(i)*(length2)/6;
    B(b1(i))=B(b1(i))-1/2*(length1+length2)*h(i)*amb(i);
end                    

%% solve matricies
solution=A\B;                    

%% draw mesh
figure(1);hold on;
title('mesh');
for i=1:length(element)
    if element(i,4)==element(i,5); % identify shape as triangle
        plot([xnodes(element(i,2)),xnodes(element(i,3))],...
            [ynodes(element(i,2)),ynodes(element(i,3))],'-k');
        plot([xnodes(element(i,3)),xnodes(element(i,4))],...
            [ynodes(element(i,3)),ynodes(element(i,4))],'-k');
        plot([xnodes(element(i,4)),xnodes(element(i,2))],...
            [ynodes(element(i,4)),ynodes(element(i,2))],'-k');
    else
        plot([xnodes(element(i,2)),xnodes(element(i,3))],...
            [ynodes(element(i,2)),ynodes(element(i,3))],'-k');
        plot([xnodes(element(i,3)),xnodes(element(i,4))],...
            [ynodes(element(i,3)),ynodes(element(i,4))],'-k');
        plot([xnodes(element(i,4)),xnodes(element(i,5))],...
            [ynodes(element(i,4)),ynodes(element(i,5))],'-k');
        plot([xnodes(element(i,5)),xnodes(element(i,2))],...
            [ynodes(element(i,5)),ynodes(element(i,2))],'-k');
    end
end
axis off
hold off;
%% plot solution
% plot(xnodes,ynodes,'k--')
% fill(xnodes,ynodes,solution)
% colormap(jet)
% colorbar
%                     
%                     
                    
figure(2)
PlotMesh(nodes,element(:,1:5),solution)

                    
                    