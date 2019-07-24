
## Wav 파일을 이용한 소리 재생
Processing 파일이 있는 위치에 자신이 재생할 wav 파일을 넣고 아래 코드를 통해 소리 재생



## Code

    import processing.sound.*; 
    SoundFile file;  
    
    file = new SoundFile(this, "파일이름.wav");  
    file.play();  



