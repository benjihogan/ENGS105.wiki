	program firstC
		implicit none 
	! first, define variables
	real, dimension(1200,6) :: A
	real, dimension(6,6) :: C
	real, dimension(6,1200) :: Atranspose
	integer :: i,j,k
	real :: total
	
	open (unit=1,file="hw0.dat",status="old")
	! create file C.dat
	open (unit=5,file="C.dat",status="new")
	
	! read matrix A
	read(1,*) ! reads first line of "1"
	read(1,*) ! reads next, or second line of "1"
	! ! we want to read thru first two lines as they are text and not our matrix A	
	
	do i=1,1200
	read(1,*) (A(i,j),j=1,6)
	end do
	
	! ! compute product C=AA'
	! ! first, we need A transposed
	do i=1,1200
		do j=1,6
			Atranspose(j,i)=A(i,j)
		end do
	end do
	
	! ! now compute B
	do i=1,6
		do j=1,6
		total=0
		do k=1,1200
	    total=total+A(k,i)*Atranspose(j,k)
		end do
		C(i,j)=total
		end do
	end do
	
	! ! write C to ascii file C.dat
	do i=1,6
	write(5,*) (C(i,j),j=1,6)
	end do
	
	end program firstC
