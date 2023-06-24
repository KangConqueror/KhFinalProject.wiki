### WebSocket 채팅 메소드

###### 새창으로 열기
```java
	/**
	 * 채팅방 생성
	 * 
	 * @param session
	 * @return 채팅방 경로
	 */
	@GetMapping("room")
	public String Chat(HttpSession session) {
		return "chat/room";
	}
```

##### WebSocketHandler
```java
package com.dds.app.socket;

import java.io.IOException;
import java.util.HashMap;
import java.util.Map;

import org.mybatis.spring.SqlSessionTemplate;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.socket.CloseStatus;
import org.springframework.web.socket.TextMessage;
import org.springframework.web.socket.WebSocketSession;
import org.springframework.web.socket.handler.TextWebSocketHandler;

import com.dds.app.chat.dao.ChatDao;
import com.dds.app.member.vo.MemberVo;

import lombok.extern.slf4j.Slf4j;

@Slf4j
public class ChatSocketServer extends TextWebSocketHandler {
	
	private final Map<String, WebSocketSession> sessionMap = new HashMap<>();
    private final ChatDao dao;
    private final SqlSessionTemplate sst;

    /**
     * DAO, SST 생성 및 값 부여
     * 
     * @param dao
     * @param sst
     */
    @Autowired
    public ChatSocketServer(ChatDao dao, SqlSessionTemplate sst) {
        this.dao = dao;
        this.sst = sst;
    }

    /**
     * WebSocket이 연결 됐을 때 동작
     * 
     * @param session
     */
    @Override
    public void afterConnectionEstablished(WebSocketSession session) throws Exception {
        MemberVo loginMember = (MemberVo) session.getAttributes().get("loginMember");
        String nick = loginMember.getNick();
        log.info("{} 연결됨", nick);
        sessionMap.put(session.getId(), session);
    }

    /**
     * 클라이언트가 보낸 메시지를 DB에 저장하고 다시 보내줌
     * WebSocketSession과 HttpSession을 연결해주는 ttpSessionHandshakeInterceptor 추가
     * 
     * @param session
     * @param message
     */
    @Override
    protected void handleTextMessage(WebSocketSession session, TextMessage message) throws Exception {
        Object loginMember = session.getAttributes().get("loginMember");
        MemberVo member = (MemberVo) loginMember;
        String sender = null;
//        String senderNo = member.getNo();
        
        if (loginMember instanceof MemberVo) {
            member = (MemberVo) loginMember;
            sender = member.getNick();
        }

        String msg = message.getPayload();
        TextMessage textMsg = new TextMessage(sender + "<br>" + msg);
        broadcast(textMsg);
        saveChatMessage(sender, msg);
    }

    /**
     * 다수의 클라이언트들이 연결 될 수 있게 브로드캐스트로 sendMessage
     * 
     * @param textMsg
     * @throws IOException
     */
    private void broadcast(TextMessage textMsg) throws IOException {
        for (WebSocketSession session : sessionMap.values()) {
            session.sendMessage(textMsg);
        }
    }

    /**
     * DB에 채팅내용 저장
     * 
     * @param sender
     * @param message
     */
    private void saveChatMessage(String sender, String message) {
        //채팅 메시지를 데이터베이스에 저장
        dao.saveChatMessage(sst , sender, message);
    }

    /**
     * WebSocket이 연결 끊겼을 때 동작
     * 
     * @param session
     * @param status
     */
    @Override
    public void afterConnectionClosed(WebSocketSession session, CloseStatus status) throws Exception {
        MemberVo loginMember = (MemberVo) session.getAttributes().get("loginMember");
        String nick = loginMember.getNick();
        log.info("{} 연결 끊김", nick);
        sessionMap.remove(session.getId());
    }
}//class
```

##### 채팅방 jsp
```java
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
    <%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
        <!DOCTYPE html>
        <html>

        <head>
            <meta charset="UTF-8">
            <title>웹소켓으로 채팅</title>
            <link rel="stylesheet" href="/app/resources/css/chat/room.css">
        </head>

        <body>
            <main>

                <div id="wrapper" class="chat-wrapper">
                    <c:forEach items="${chatMessages}" var="message">
                        <div class="chatMessage">
                            <div class="${message.sender eq loginMember.nick ? 'myNick-area' : 'anotherNick-area'}">
                                ${message.sender}
                            </div>
                            <div class="${message.sender eq loginMember.nick ? 'myMsg-area' : 'anotherMsg-area'}">
                                ${message.msg}
                            </div>
                        </div>
                    </c:forEach>
                </div>

                <footer>
                    <form onsubmit="event.preventDefault(); sendMsg();">
                        <input type="text" name="msg">
                        <input type="submit" value="전송">
                    </form>
                </footer>
            </main>

            <script>
                const socket = new WebSocket("ws://127.0.0.1:8888/app/server");

                socket.onopen = function () {
                    console.log("웹소켓 연결됨 !!!");
                }
                socket.onclose = function () {
                    console.log("웹소켓 끊김 ...");
                }
                socket.onerror = function () {
                    console.log("웹소켓 연결 실패 ...");
                }

                socket.onmessage = function (event) {
                    const receivedMsg = event.data;

                    const separatorIndex = receivedMsg.indexOf("<br>");
                    const sender = receivedMsg.substring(0, separatorIndex);
                    const msg = receivedMsg.substring(separatorIndex + 4);

                    const messageContainer = document.createElement("div");
                    messageContainer.className = sender === "${loginMember.nick}" ? "myMsg-area" : "anotherMsg-area";

                    const messageContent = document.createElement("span");
                    messageContent.innerHTML = msg;

                    const nickContainer = document.createElement("div");
                    nickContainer.className = sender === "${loginMember.nick}" ? "myNick-area" : "anotherNick-area";
                    nickContainer.innerHTML = sender;

                    const chatArea = document.getElementById("wrapper");
                    chatArea.appendChild(nickContainer);
                    chatArea.appendChild(messageContainer);
                    messageContainer.appendChild(messageContent);

                    // 스크롤을 맨 아래로 이동
                    chatArea.scrollTop = chatArea.scrollHeight;
                };

                function sendMsg() {
                    const msgInput = document.querySelector("input[name=msg]");
                    const msg = msgInput.value.trim();

                    if (msg !== "") {
                        socket.send(msg);
                        msgInput.value = "";
                    }
                }

             

                function Nick() {
                    let Nick = "${message.sender eq loginMember.nick ? 'myNick-area' : 'anotherNick-area'}";
                    return Nick;
                }

                function Msg() {
                    let Msg = "${message.sender eq loginMember.nick ? 'myMsg-area' : 'anotherMsg-area'}";
                    return Msg;
                }
            </script>
        </body>
        </html>
```

### 쿼리문

```xml
 <insert id="insertChatMessage" parameterType="java.util.Map">
        INSERT INTO CHAT_MESSAGE 
        (
        	NO,
        	SENDER, 
        	<!-- RECIPIENT,  -->
        	MESSAGE
        )
        VALUES 
        (
        	SEQ_CHAT_MESSAGE_NO.NEXTVAL,
        	#{sender}, 
        	<!-- #{recipient},  -->
        	#{message}
        )
    </insert>
```

<image src="https://github.com/KangConqueror/KhFinalProject/blob/main/ImageFolder/chatRoom.png"/>