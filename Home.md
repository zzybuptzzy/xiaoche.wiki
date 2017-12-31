
//定义引脚
int Left_motor_go = 5;        //左电机前进 AIN1
int Left_motor_back = 9;      //左电机后退 AIN2

int Right_motor_go = 6;       //右电机前进 BIN1
int Right_motor_back = 10;     //右电机后退 BIN2


const int FollowSensorLeft =  A4;   //定义左边跟随的红外传感器引脚为A3
const int FollowSensorRight = A5;   //定义右边跟随的红外传感器引脚为A1

int LeftSensorValue ;              //定义变量来保存红外传感器采集的数据大小
int RightSensorValue ;

/**
* Function       setup
* @author        Danny
* @date          2017.07.25
* @brief         初始化配置
* @param[in]     void
* @retval        void
* @par History   无
*/
void setup()
{
  //初始化电机驱动IO口为输出方式
  pinMode(Left_motor_go, OUTPUT);
  pinMode(Left_motor_back, OUTPUT);
  pinMode(Right_motor_go, OUTPUT);
  pinMode(Right_motor_back, OUTPUT);



  //定义左右传感器为输入接口
  pinMode(FollowSensorLeft, INPUT);
  pinMode(FollowSensorRight, INPUT);


  //左右传感器初始化为高电平
  digitalWrite(FollowSensorLeft, HIGH);
  digitalWrite(FollowSensorRight, HIGH);
  

}
/**
* Function       run
* @author        Danny
* @date          2017.07.25
* @brief         小车前进
* @param[in]     void
* @param[out]    void
* @retval        void
* @par History   无
*/
void run()     // 前进
{
  digitalWrite(Right_motor_go,HIGH);  // 右电机前进
  digitalWrite(Right_motor_back,LOW);     
  analogWrite(Right_motor_go,200);//PWM比例0~255调速，左右轮差异略增减
  analogWrite(Right_motor_back,0);
  digitalWrite(Left_motor_go,HIGH);  // 左电机前进
  digitalWrite(Left_motor_back,LOW);
  analogWrite(Left_motor_go,200);//PWM比例0~255调速，左右轮差异略增减
  analogWrite(Left_motor_back,0);
  //delay(time * 100);   //执行时间，可以调整  
}

void brake(int time)  //刹车，停车
{
  digitalWrite(Right_motor_go,LOW);
  digitalWrite(Right_motor_back,LOW);
  digitalWrite(Left_motor_go,LOW);
  digitalWrite(Left_motor_back,LOW);
  delay(time * 100);//执行时间，可以调整  
}



void spin_left(int time)         //右转(右轮后退，左轮前进)
{
  digitalWrite(Right_motor_go,HIGH);  // 右电机后退
  digitalWrite(Right_motor_back,LOW);
  analogWrite(Right_motor_go,0); 
  analogWrite(Right_motor_back,100);//PWM比例0~255调速
  digitalWrite(Left_motor_go,LOW);   //左电机前进
  digitalWrite(Left_motor_back,HIGH);
  analogWrite(Left_motor_go,250); 
  analogWrite(Left_motor_back,0);//PWM比例0~255调速
  delay(time * 100);  //执行时间，可以调整  
}
void spin_right(int time)        //左转(左轮后退，右轮前进)
{
  digitalWrite(Right_motor_go,LOW);   //右电机前进
  digitalWrite(Right_motor_back,HIGH);
  analogWrite(Right_motor_go,250); 
  analogWrite(Right_motor_back,0);//PWM比例0~255调速
  digitalWrite(Left_motor_go,HIGH);//左轮后退
  digitalWrite(Left_motor_back,LOW);
  analogWrite(Left_motor_go,0); 
  analogWrite(Left_motor_back,100);//PWM比例0~255调速
  delay(time * 100);  //执行时间，可以调整    
}

void back()          //后退
{
  digitalWrite(Right_motor_go,LOW);  //右轮后退
  digitalWrite(Right_motor_back,LOW);
  analogWrite(Right_motor_go,0);
  analogWrite(Right_motor_back,0);//PWM比例0~255调速
  digitalWrite(Left_motor_go,LOW);  //左轮后退
  digitalWrite(Left_motor_back,LOW);
  analogWrite(Left_motor_go,0);
  analogWrite(Left_motor_back,0);//PWM比例0~255调速     //执行时间，可以调整  
}

/**
* Function       key_scan
* @author        Danny
* @date          2017.07.25
* @brief         按键检测(包含软件按键去抖)
* @param[in]     void
* @param[out]    void
* @retval        void
* @par History   无
*/

/**
* Function       loop
* @author        Danny
* @date          2017.07.25
* @brief         先调用setup初始化配置里面的按键扫描函数，接着红外跟随模式开启
* @param[in]     void
* @retval        void
* @par History   无
*/
void loop()
{ 
    //遇到跟随物,红外跟随模块的指示灯亮,端口电平为LOW
    //未遇到跟随物,红外跟随模块的指示灯灭,端口电平为HIGH
    LeftSensorValue  = digitalRead(FollowSensorLeft);
    RightSensorValue = digitalRead(FollowSensorRight);

    if (LeftSensorValue == LOW && RightSensorValue == LOW)
    {
      run();        //当两侧均检测到跟随物时调用前进函数
    }
    else if (LeftSensorValue == LOW && RightSensorValue == HIGH)
    {
      spin_right(2); //左边探测到有跟随物，有信号返回，原地向左转
    }
    else if (RightSensorValue == LOW && LeftSensorValue == HIGH)
    {
      spin_left(2);//右边探测到有跟随物，有信号返回，原地向右转
    }
    else
    {
      back();     //当两侧均未检测到跟随物时停止
    }
}