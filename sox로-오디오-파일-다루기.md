# Sox로 오디오 파일 다루기

## sox installation (Windows, chocolatey)
$ choco install sox.portable


## sox usage
### 오디오 파일 재생 & 정보 출력
$ play sample.wav

### 오디오 파일 인코딩 (LINEAR16)
$ sox sample.wav --channels=1 --bits=16 --rate=16000 --encoding=signed-integer --endian=little sample.raw

### LINEAR16 파일 재생
$ play --channels=1 --bits=16 --rate=16000 --encoding=signed-integer --endian=little sample.raw