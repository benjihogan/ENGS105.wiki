	program first
		implicit none 
	! first, define variables
	real, dimension(1200,6) :: A
	real, dimension(6,6) :: B
	real, dimension(6,1200) :: Atranspose

	integer :: i,j,k
	real :: minA, maxA, total, meansquaredA
	
	open (unit=1,file="hw0.dat",status="old")
	! create file B.dat
	open (unit=2,file="B.dat",status="new")
	
	! read matrix A
	read(1,*) ! reads first line of "1"
	read(1,*) ! reads next, or second line of "1"
	! ! we want to read thru first two lines as they are text and not our matrix A	
	
	do i=1,1200
	read(1,*) (A(i,j),j=1,6)
	end do
	
	! find max in A
	! find min in A
	maxA=A(1,1)
	minA=maxA
	total=0
	do i=1,1200
		do j=1,6
			if (A(i,j)>maxA) then
				maxA=A(i,j) ! find max in A
			end if
			if (A(i,j)<minA) then
				minA=A(i,j) ! find min in A
			end if
			total=total+A(i,j)**2 ! find total for mean squared value
		end do
	end do
	
	meansquaredA=total/(1200*6)! divide by # of entries for mean squared entries
	
	write(*,*) 'the maximum entry in A is ',maxA
	write(*,*) 'the minimum entry in A is ',minA
	write(*,*) 'the mean of all entries squared in A is ',meansquaredA
	
	! ! compute product B=A'A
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
	    total=total+Atranspose(j,k)*A(k,i)
		end do
		B(i,j)=total
		end do
	end do
	
	! ! write B to ascii file B.dat
	do i=1,6
	write(2,*) (B(i,j),j=1,6)
	end do
	
	end program first
