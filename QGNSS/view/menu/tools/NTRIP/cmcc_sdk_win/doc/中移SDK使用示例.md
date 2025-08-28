## 使用说明

main.c

```c
#include <stdio.h>
#include "libapi.h"

#define MAX_BUF_LEN1 1024
#define MAX_BUF_LEN2 4096    //RTCM信息字节数

 /*以下三个socket相关函数需要用户根据自己的平台来实现*/
int LinkTCPServer(char *server_ip, int port);//连接中移差分服务器,返回值给出fd
int TcpSendMsg(int fd, char *msg, int msg_len);//向中移差分服务器发送消息
int TcpRecvMsg(int fd, char *msg, int msg_len);//从中移差分服务器接收消息

int connectNtripAuth(char *in_buf,int in_buf_size,char *out_buf, int *out_buf_size,int socket_fd){
    TcpSendMsg(socket_fd,in_buf,in_buf_size);
    *out_buf_size = TcpRecvMsg(socket_fd,out_buf,*out_buf_size);
}
int connectNtripRTCM(char *in_buf,int in_buf_size,char *out_buf, int *out_buf_size,int socket_fd){
    TcpSendMsg(socket_fd,in_buf,in_buf_size);
    *out_buf_size = TcpRecvMsg(socket_fd,out_buf,*out_buf_size);
}

UserNtripInfo_t* setUserInfo(const char *user,const char *pwd,const char *device_id,const char *mountpoint,
int freq,ENUM_AUTHTYPE authtype){
    UserNtripInfo_t *userntripinfo = NULL;
    userntripinfo = (UserNtripInfo_t*)malloc(sizeof(UserNtripInfo_t));
    if(userntripinfo != NULL){
        strcpy(userntripinfo->user, user);
        strcpy(userntripinfo->pwd, pwd);
        strcpy(userntripinfo->device_id, device_id);
        strcpy(userntripinfo->mountpoint,mountpoint);
        userntripinfo->Freq=freq;
        userntripinfo->authtype=authtype;
    }
    return userntripinfo;
}

FrameEpochInfo_t* setInfo_fr_ep(const char *frame,const char *epoch){
    FrameEpochInfo_t *fr_ep = NULL;
    fr_ep = (FrameEpochInfo_t*)malloc(sizeof(FrameEpochInfo_t));
    if(fr_ep != NULL){
        strcpy(fr_ep->frame,frame);
        strcpy(fr_ep->epoch,epoch);
    }
    return fr_ep;
}

int main(int argc,char* argv[]){
    /*变量定义及初始化*/
    unsigned int req_buf_len = MAX_BUF_LEN1;
    int auth_buf_size = MAX_BUF_LEN1,auth_out_len = MAX_BUF_LEN1,gga_len = MAX_BUF_LEN1;
    int rtcm_len = MAX_BUF_LEN2,rtcm_out_len = MAX_BUF_LEN2;
    char req_buf[MAX_BUF_LEN1], auth_buf[MAX_BUF_LEN1], auth_out_buf[MAX_BUF_LEN1],gga_buf[MAX_BUF_LEN1];
    char rtcm_buf[MAX_BUF_LEN2],rtcm_out_buf[MAX_BUF_LEN2];
    UserNtripInfo_t *ntrip;
    FrameEpochInfo_t *fr_ep;                                      
    UserErrorCode_t auth_state,rtcm_state;                   
    char gga[] = "$GPGGA,023352.55,3113.2180600,N,12148.8000000,E,1,00,1.0,-6.078,M,11.078,M,0.0,*60\r\n";
    int socket_fd = -1;
    int i;int j = 0;
    
    /*服务器信息配置*/
    char server_ip[] = "sdk.pnt.10086.cn";                                    //服务器ip 
    int server_port = 8102;                                                   //服务器端口(使用自定义历元框架需设置为8105)
    
    ntrip = setUserInfo("username","password","deviceid","MountPoint",Freq,CMCC_AUTHTYPE_X); //初始化ntrip配置账户信息
    fr_ep = setInfo_fr_ep("frame","epoch");                                                  //初始化fr_ep配置历元框架
    /*链接中移差分服务器*/
    socket_fd = LinkTCPServer(server_ip,server_port);                         //与服务器建立socket连接，给出fd
    /*生成并封装鉴权请求信息*/
    int req_len = constructAuthRequest(ntrip,req_buf,&req_buf_len);           //生成并封装鉴权请求信息
    // int req_len = constructAuthRequest_fr_ep(ntrip,fr_ep,req_buf,&req_buf_len);           //生成并封装带框架历元鉴权信息
    free(ntrip);
    free(fr_ep);
    if(req_len<0){
        goto CONN_ERROR;
    }
    /*向服务器发送鉴权请求信息并解析鉴权请求结果*/
    connectNtripAuth(req_buf,req_buf_len,auth_buf,&auth_buf_size,socket_fd);    //向服务器发送鉴权请求，接收鉴权结果
    auth_state = handleAuthResponse(auth_buf,auth_buf_size,auth_out_buf,&auth_out_len);//解析鉴权服务信息
    printf("auth_state = %d\n",auth_state);
    if (auth_state != CMCC_IDS_STATUS_AUTH_SUCCESS){
        goto CONN_ERROR;
    }
    /*鉴权成功则进入收发差分信息循环*/
    while(1){
		/*封装GGA信息*/
        constructRtcmRequest(gga,strlen(gga),gga_buf,&gga_len);           //封装原始GGA信息
        // constructRtcmIonoRequest(gga,strlen(gga),gga_buf,&gga_len);
		/*向中移服务器发送GGA信息，接收RTCM信息*/
        connectNtripRTCM(gga_buf,gga_len,rtcm_buf,&rtcm_len,socket_fd);   //向服务器发送GGA信息,接收RTCM信息
		/*解析服务器返回RTCM信息*/
        rtcm_state = handleRtcmResponse(rtcm_buf,rtcm_len,rtcm_out_buf,&rtcm_out_len); //解析RTCM信息
        printf("rtcm_state = %d\n",rtcm_state);
        for (i = 0; i < rtcm_out_len; i++) {                                           
            printf("%02hhx ", *((char*)rtcm_out_buf + i));                            //可打印查看返回的RTCM信息内容
        }
        j++;
        printf("\n\n*******************one loop end,this is the %d loop*******************\n\n",j);
        sleep(1);
    }
    return 0;
    
CONN_ERROR:
    close(socket_fd);
    socket_fd = -1;
    return -1;
}
```

