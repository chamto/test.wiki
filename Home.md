Welcome to the test wiki!
ㄴㅇㄹㄴㅇㄹ

IvVector3   
		IvQuat::Rotate( const IvVector3& vector ) const
	{
		ASSERT( IsUnit() );

		float vMult = 2.0f*(x*vector.x + y*vector.y + z*vector.z);
		float crossMult = 2.0f*w;
		float pMult = crossMult*w - 1.0f;

		return IvVector3( pMult*vector.x + vMult*x + crossMult*(y*vector.z - z*vector.y),
			pMult*vector.y + vMult*y + crossMult*(z*vector.x - x*vector.z),
			pMult*vector.z + vMult*z + crossMult*(x*vector.y - y*vector.x) );

	}  ```_``_```