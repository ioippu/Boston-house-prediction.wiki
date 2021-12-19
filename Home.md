Welcome to the Boston-house-prediction wiki!


check( feature ):
	flag = False 
	for i in dfdata[feature]: # 檢查CRIM是否都為合理值
	  if(i < 0 or i > 100): 
	    flag = True
	    break
	ret
print(flag)
