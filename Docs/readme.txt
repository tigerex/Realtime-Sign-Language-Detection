### Knonw Bug With YOLOv8 and Pytorch

- If Pytorch is not found => bugged
	#Solution: install Visual C/C++ Compiler Community 2022 then reset
	#Reference: https://github.com/ultralytics/ultralytics/issues/12993

- If prediction is bombarded with false detection => bugged
	#Solution: downgrade Pytorch to 2.3.0 then reset
	#Reference: https://github.com/ultralytics/ultralytics/issues/15798