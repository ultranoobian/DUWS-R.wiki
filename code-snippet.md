this addEventHandler ["IncomingMissile", 
	{
		playSound "alarmCar";
		_azi = player getDir (_this select 3);
		titleText [format["Incoming Missile: Bearing %1", str floor _azi], "PLAIN", 0.4];
	}]; 
