%% Ben Hogan ENGS 105 HW0 
load('B.dat')
figure(1)
plot(1:6,diag(B),'o')
ylabel('Diagonal of B');xlabel('Row index in B');
figure(2)
plot(1:6,-sqrt(diag(B)),'o')
ylabel('negative sqrt of diagonal of B');xlabel('Row index in B');
% symmetry check:
for i=1:6,
    for j=1:6;
        difference(i,j)=abs(B(i,j)-B(j,i));
    end
end

D=sum(sum(difference)');
mean=D/36;
RMS=mean^2/36;
Max=max(D);

% normalized symmetry check
for i=1:6,
    for j=1:6;
        normalized_difference(i,j)=abs((B(i,j)-B(j,i))/((B(i,j)+B(j,i))/2));
    end
end
D_normalized=sum(sum(normalized_difference)');
mean_normalized=D_normalized/36;
RMS=mean_normalized^2/36;
Max_normalized=max(D);
figure(3)
plot(1:6,B(:,3),'o');
xlabel('Row index in B');ylabel('values of 3rd row in B');
k=1;
for i=1+2:length(B);
second_subdiagonal(k)=B(i,i-2);
k=k+1;
end
figure(4)
plot(1:length(second_subdiagonal),second_subdiagonal,'o');
xlabel('index in B');ylabel('value of entry in 2^{nd} subdiagonal');
%% repeat for C
load('C.dat')
figure(5)
plot(1:6,diag(C),'o')
ylabel('Diagonal of C');xlabel('Row index in C');
figure(6)
plot(1:6,-sqrt(diag(C)),'o')
ylabel('negative sqrt of diagonal of C');xlabel('Row index in C');
% symmetry check:
for i=1:6;
    for j=1:6;
        Cdifference(i,j)=abs(C(i,j)-C(j,i));
    end
end

CD=sum(sum(Cdifference)');
Cmean=CD/36;
CRMS=Cmean^2/36;
CMax=max(CD);

% normalized symmetry check
for i=1:6,
    for j=1:6;
        Cnormalized_difference(i,j)=abs((C(i,j)-C(j,i))/((C(i,j)+C(j,i))/2));
    end
end
CD_normalized=sum(sum(Cnormalized_difference)');
Cmean_normalized=CD_normalized/36;
CRMS=CD_normalized^2/36;
CMax_normalized=max(CD_normalized);
figure(7)
plot(1:6,C(:,3),'o');
xlabel('Row index in C');ylabel('values of 3rd row in C');
k=1;
for i=1+2:length(C);
Csecond_subdiagonal(k)=C(i,i-2);
k=k+1;
end
figure(8)
plot(1:length(Csecond_subdiagonal),Csecond_subdiagonal,'o');
xlabel('index in C');ylabel('value of entry in 2^{nd} subdiagonal');