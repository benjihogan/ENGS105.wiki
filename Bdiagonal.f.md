	program Bdiagonal

	Real B(6,6), Bdiag(6)

	! files
	Open (unit=1, file="B.dat", status="unknown")
	Open (unit=2, file="Bdiag.dat", status="unknown")
	
	! matrix B
	do i=1,6
	read(1,*) (B(i,j), j=1,6)
	enddo

	! write ascii file Bdiagonal
	do i=1,6
	Bdiag(i)=B(i,i)
	write(2,*) Bdiag(i)
	enddo

	end program Bdiagonal
