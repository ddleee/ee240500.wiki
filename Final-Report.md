##Final Report  
* **final demo**  
  透過膚色辨識的影像處理，達到模擬作開方向盤的動作就可以操控 Boe-Bot 機器人，並且在其上設置 whisker ，計算碰撞次數達到上限即停止遙控功能。  
  
* **實作過程**  
  Qt 在這次的 final demo 上佔了絕大部分的難度，我以原本 lab 使用到的 opencvsample code 為範本做修改，在其內部的 imageprocess.c 檔新增膚色辨識的影像處理，透過將原色調 image 轉到不同的色調中，並設置人體膚色的色調範圍，透過數值的比較，若落在範圍區間內則判定為皮膚，落在色調範圍區間外，則判定是雜物去除 ( black )。有了膚色辨識之後，再透過切割影片的範圍，並統計其範圍內有多少"皮膚"，如此一來就可以判定拳頭在影片的何處，也就可以做出判定方向盤左轉右轉的動作。  
  
  但是在實作時又出現一個問題，就是影像視窗在不同的環境下( ARM, Desktop )會有不同的大小，從原本的 960*640 會變成 1280*960 ，原先在電腦上設定的判定範圍值也會一併跑掉，所以又得重新在 ARM 環境下修正其範圍參數，並且在同時顯示一般影像與影像處理影像的狀況下，回有影像 lag 的狀況，如果能夠將 subwindow 的影像停止播放，相信他會有更好的效果可以體驗。  
  
* **Demo**  
  Demo 影片  
  https://www.youtube.com/watch?v=DiqtxhF5Ezw  
  
* **Code**  
 ***Skin Detection & 範圍判定***  
`bool R1(int R, int G, int B) {
    bool e1 = (R>95) && (G>40) && (B>20) && ((max(R,max(G,B)) - min(R, min(G,B)))>15) && (abs(R-G)>15) && (R>G) && (R>B);
    bool e2 = (R>220) && (G>210) && (B>170) && (abs(R-G)<=15) && (R>B) && (G>B);
    return (e1||e2);
}

bool R2(float Cr, float Cb) {  // float Y,
    bool e3 = Cr <= 1.5862*Cb+20;
    bool e4 = Cr >= 0.3448*Cb+76.2069;
    bool e5 = Cr >= -4.5652*Cb+234.5652;
    bool e6 = Cr <= -1.15*Cb+301.75;
    bool e7 = Cr <= -2.2857*Cb+432.85;
    return e3 && e4 && e5 && e6 && e7;
}

bool R3(float H) {    // , float S, float V
    return (H<25) || (H > 230);
}

cv::Mat ImageProcess::GetSkin(cv::Mat &src) {
    int upright=0,downright=0,midright=0;
    int upleft=0,downleft=0,midleft=0;
    int mid=0;
    // allocate the result matrix
    Mat dst = src.clone();`

    `/*Vec3b cwhite = Vec3b::all(255);*/
    Vec3b cblack = Vec3b::all(0);

    Mat src_ycrcb, src_hsv;
    // OpenCV scales the YCrCb components, so that they
    // cover the whole value range of [0,255], so there's
    // no need to scale the values:
    cvtColor(src, src_ycrcb, CV_BGR2YCrCb);
    // OpenCV scales the Hue Channel to [0,180] for
    // 8bit images, so make sure we are operating on
    // the full spectrum from [0,360] by using floating
    // point precision:
    src.convertTo(src_hsv, CV_32FC3);
    cvtColor(src_hsv, src_hsv, CV_BGR2HSV);
    // Now scale the values between [0,255]:
    normalize(src_hsv, src_hsv, 0.0, 255.0, NORM_MINMAX, CV_32FC3);

    for(int i = 0; i < src.rows; i++) {
        for(int j = 0; j < src.cols; j++) {

            Vec3b pix_bgr = src.ptr<Vec3b>(i)[j];
            int B = pix_bgr.val[0];
            int G = pix_bgr.val[1];
            int R = pix_bgr.val[2];
            // apply rgb rule
            bool a = R1(R,G,B);

            Vec3b pix_ycrcb = src_ycrcb.ptr<Vec3b>(i)[j];
            /*int Y = pix_ycrcb.val[0];*/
            int Cr = pix_ycrcb.val[1];
            int Cb = pix_ycrcb.val[2];
            // apply ycrcb rule
            bool b = R2(Cr,Cb);     //Y,

            Vec3f pix_hsv = src_hsv.ptr<Vec3f>(i)[j];
            float H = pix_hsv.val[0];
            /*float S = pix_hsv.val[1];*/
            /*float V = pix_hsv.val[2];*/
            // apply hsv rule
            bool c = R3(H);     // ,S ,V

            if(!(a&&b&&c))
                dst.ptr<Vec3b>(i)[j] = cblack;
            else{
                if(i<173 && i>0 && j<506 && j>248)      // right part
                    upright++;
                if(i<519 && i>346 && j<506 && j >248)
                    downright++;
                if(i<=346 && i>=173 && j<506 && j>248)
                    midright++;
                if(i<173 && i>0 && j<1280 && j>1022)      // left part
                    upleft++;
                if(i<519 && i>346 && j<1280 && j>1022)
                    downleft++;
                if(i<=346 && i>=173 && j<1280 && j>1022)
                    midleft++;
                if(j>=506 && j<=1022)    // mid
                    mid++;
            }
        }
    }

    int threshold = 10000;
    bool ur=0,mr=0,dr=0;
    bool ul=0,ml=0,dl=0;
    bool m=0;
    if(mid>=threshold) m=1;
    if(upright>=threshold) ur=1;
    if(midright>=threshold) mr=1;
    if(downright>=threshold) dr=1;

    if(ur&&mr){
        if(upright-midright>=0) mr=0;
        else ur=0;
    }
    if(ur&&dr){
        if(upright-downright>=0) dr=0;
        else ur=0;
    }
    if(mr&&dr){
        if(midright-downright>=0) dr=0;
        else mr=0;
    }
    if(ur&&mr&&dr){
        if(upright-midright>=0 && upright-downright>=0){
            mr=0;
            dr=0;
        }
        else if(midright-upright>=0 && midright-downright>=0){
            ur=0;
            dr=0;
        }
        else{
            ur=0;
            mr=0;
        }
    }

    if(upleft>=threshold) ul=1;
    if(midleft>=threshold) ml=1;
    if(downleft>=threshold) dl=1;

    if(ul&&ml){
        if(upleft-midleft>=0) ml=0;
        else ul=0;
    }
    if(ul&&dl){
        if(upleft-downleft>=0) dl=0;
        else ul=0;
    }
    if(ml&&dl){
        if(midleft-downleft>=0) dl=0;
        else ml=0;
    }
    if(ul&&ml&&dl){
        if(upleft-midleft>=0 && upleft-downleft>=0){
            ml=0;
            dl=0;
        }
        else if(midleft-upleft>=0 && midleft-downleft>=0){
            ul=0;
            dl=0;
        }
        else{
            ul=0;
            ml=0;
        }
    }
    if(m && ml && mr){      // forward
        xbee->setDir('f');
        xbee->start();
        cout<<"f"<<endl;
    }
    else if(m && ur && dl){ // left
        xbee->setDir('l');
        xbee->start();
        cout<<"l"<<endl;
    }
    else if(m && ul && dr){ // right
        xbee->setDir('r');
        xbee->start();
        cout<<"r"<<endl;
    }
    else if(m && dr && dl){ // back
        xbee->setDir('b');
        xbee->start();
        cout<<"b"<<endl;
    }
    else if(m){             // stop
        xbee->setDir('s');
        xbee->start();
        cout<<"s"<<endl;
    }
    /*cout<<"upright "<<upright<<" "<<ur<<endl;
    cout<<"midright "<<midright<<" "<<mr<<endl;
    cout<<"downright "<<downright<<" "<<dr<<endl;
    cout<<"mid "<<mid<<" "<<m<<endl;
    cout<<"upleft "<<upleft<<" "<<ul<<endl;
    cout<<"midleft "<<midleft<<" "<<ml<<endl;
    cout<<"downleft "<<downleft<<" "<<dl<<endl;
    cout<<"---------"<<endl;*/

    return dst;
}
`  
  
 ***servo.c***  
`#include "simpletools.h" `  
`#include "servo.h" `  
`#include "fdserial.h" `  
`#include "servodiffdrive.h" `  

`#define PIN_XBEE_RX      0 `  
`#define PIN_XBEE_TX      1 `  
`#define PIN_SERVO_LEFT  14 `  
`#define PIN_SERVO_RIGHT 15 `  

`volatile int ch;
//volatile int turn=0;
//volatile unsigned int lockR;            // Lock ID 

int * cog_ptr[8];
int pinLeft, pinRight, rampLeft, rampRight;   // Variables shared by functions
volatile fdserial *xbee;
int crash=0;

void XBee();
//void robot();
void forward();
void right();
void left();
void back();
void stop();
void WR();
void WL();
char char2lowercase (char c);

int main (void) {
  xbee = fdserial_open(PIN_XBEE_RX, PIN_XBEE_TX, 0, 9600);
  //drive_pins(PIN_SERVO_LEFT, PIN_SERVO_RIGHT);    // Set the Left and Right servos
  cog_ptr[1] = cog_run(&XBee,32);
  
  while(1)
  {
      ch = char2lowercase(ch);
      int wL = input(7);                          // Left whisker -> wL variable
      int wR = input(8);                          // Right whisker -> wR variable
      //print("wl=%d, wr=%d\n",wL,wR);
      if(wR == 0)                                 // Just right whisker
      {
        WR();
        crash++;
        pause(1000);
      }
      else if(wL == 0)                            // Just left whisker
      {
        WL();
        crash++;
        pause(1000);
      } `
      
      `if(crash >= 5)
      {
        freqout(4, 1000, 3000);   // piezo-beep, gameover
        cog_end(cog_ptr[1]);
        break;
      }      
      
      switch ((char) ch)
      {
        case 'f':
          print("%c", (char) ch);
          //cog_ptr[6] = cog_run(&forward,64);                //Ask a cog to run the function robot()
          forward();
          break;
        case 'l':
          print("%c", (char) ch);
          left();
          break;
        case 'r':
          print("%c", (char) ch);
          right();
          break;
        case 'b':
          print("%c", (char) ch);
          back();
          break;
        case 's':
          print("%c", (char) ch);
          //cog_ptr[6] = cog_run(&stop,64);
          stop();
          break;
        default:
           print("%c", (char) ch);
      }
    pause(1);
  }    

  return 0;
}


void XBee(){
   
   putchar(CLS);
   fdserial_rxFlush(xbee);
   while(1){
     ch = fdserial_rxChar(xbee);
     fdserial_txChar(xbee, ch);
     fdserial_txFlush(xbee);
   }
}  

/*void robot(){
  lockR = locknew();                              // Check out a lock
  //servo_angle(PIN_SERVO_MID, 900);                // Turn the standard servo to 90 degrees
  servo_stop();                                   // Close those Cogs which control the servo 
  //cog_ptr[7] = cog_run(&PING,16);                 // Ask a cog to run the function PING()
  while(1){
    pause(10);
    while(lockset(lockR));                        // Set the lock
      
      servo_stop();
      lockclr(lockR);

  }    
}*/

void forward(){                                     // go forward
  servo_speed(PIN_SERVO_LEFT,50);
  servo_speed(PIN_SERVO_RIGHT,-50);
  pause(50); 
}
void right(){                                     // go forward
  servo_speed(PIN_SERVO_LEFT,70);
  servo_speed(PIN_SERVO_RIGHT,-30);
  pause(50);
}
void left(){                                     // go forward
  servo_speed(PIN_SERVO_LEFT,30);
  servo_speed(PIN_SERVO_RIGHT,-70);
  pause(50);
}
void back(){                                     // go forward
  servo_speed(PIN_SERVO_LEFT, -50);
  servo_speed(PIN_SERVO_RIGHT,50);
  pause(50);
}
void stop(){
  servo_speed(PIN_SERVO_LEFT,0);
  servo_speed(PIN_SERVO_RIGHT,0);
  pause(50);
}  

void WR(){
  servo_speed(PIN_SERVO_LEFT, -100);                  // Back up 0.5 seconds
  servo_speed(PIN_SERVO_RIGHT, 100);
  pause(500);
  servo_speed(PIN_SERVO_LEFT, -100);                   // Turn left 0.22 seconds
  servo_speed(PIN_SERVO_RIGHT, -100);
  pause(220);
  servo_speed(PIN_SERVO_LEFT,0);
  servo_speed(PIN_SERVO_RIGHT,0);
}

void WL(){
  servo_speed(PIN_SERVO_LEFT, -100);                  // Back up 0.5 seconds
  servo_speed(PIN_SERVO_RIGHT, 100);
  pause(500);
  servo_speed(PIN_SERVO_LEFT, 100);                   // Turn right 0.22 seconds
  servo_speed(PIN_SERVO_RIGHT, 100);
  pause(220);
  servo_speed(PIN_SERVO_LEFT,0);
  servo_speed(PIN_SERVO_RIGHT,0);
}

char char2lowercase (char c) {
	return ('A'<=c && c<='Z') ? c+32 : c;
}

`