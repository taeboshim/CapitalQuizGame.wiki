import java.io.*;
import java.net.*;
import java.util.HashMap;

public class QuizGameServer1 {
    public static void main(String[] args) {
        int port = 1234; // 서버 포트 번호 설정
        HashMap<String, String> quiz = new HashMap<>(); // 나라와 수도를 저장하는 퀴즈 데이터
        quiz.put("South Korea", "Seoul");
        quiz.put("Japan", "Tokyo");
        quiz.put("France", "Paris");
        quiz.put("Germany", "Berlin");
        quiz.put("Canada", "Ottawa");

        try (ServerSocket serverSocket = new ServerSocket(port)) { // 서버 소켓 생성
            System.out.println("QuizGameServer1 is running on port " + port);
            
            Socket clientSocket = serverSocket.accept(); // 클라이언트로부터 연결 요청 대기
            System.out.println("Client connected!");

            // 클라이언트와 데이터 송수신을 위한 스트림 생성
            try (BufferedReader in = new BufferedReader(new InputStreamReader(clientSocket.getInputStream()));
                 PrintWriter out = new PrintWriter(clientSocket.getOutputStream(), true)) {

                int score = 0; //클라이언트가 맞힌 문제의 개수

                // 퀴즈 진행
                for (String country : quiz.keySet()) {
                    out.println("What is the capital of " + country + "?"); // 나라의 수도를 묻는 질문 전송
                    String answer = in.readLine(); // 클라이언트에서 한 행의 문자열을 읽음

                    // 클라이언트의 답변 평가
                    if (answer != null && answer.equalsIgnoreCase(quiz.get(country))) { // 정답인 경우
                        out.println("Correct!");
                        score++;
                    } 
                    else if (answer.equalsIgnoreCase("bye"))  // 클라이언트에서 'bye'를 입력한 경우
                        break;
                    else {
                        out.println("Incorrect! The answer is " + quiz.get(country) + "."); // 오답인 경우
                    }
                }

                // 최종 점수 계산 및 클라이언트에 전송
                out.println("Quiz Over! Your final score : " + ((double) score / quiz.size()) * 100 + "%");
            }
        } catch (IOException e) {
            // 예외 처리: 서버 에러 발생 시 메시지 출력
            System.err.println("Server error: " + e.getMessage());
        }
    }
}


import java.io.*;
import java.net.*;

public class QuizGameClient1 {
    public static void main(String[] args) {
        String serverAddress = "localhost"; // 서버 주소 : localhost
        int port = 1234;                   // 서버 포트 번호 : 1234

        // 서버와의 연결을 시도하고 입출력 스트림 생성
        try (Socket socket = new Socket(serverAddress, port); // 클라이언트 소켓 생성
             BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream())); // 서버로부터 입력받는 스트림
             PrintWriter out = new PrintWriter(socket.getOutputStream(), true); // 서버로 데이터를 보내는 스트림
             BufferedReader console = new BufferedReader(new InputStreamReader(System.in))) { // 사용자 입력 스트림

            System.out.println("Connected to QuizGameServer1!");
            System.out.println("You can quit the game by answerin   g 'bye'.");

            String question; // 서버로부터 받은 질문 저장
            while ((question = in.readLine()) != null) { // 서버에서 질문이 올 때까지 대기
                System.out.println("Server: " + question); // 서버의 질문 출력
                System.out.print("Your answer: ");
                String answer = console.readLine(); // 클라이언트의 답변 읽기
                out.println(answer); // 서버로 답변 전송

                String feedback = in.readLine(); // 서버로부터 정답/오답 피드백 수신
                System.out.println("Server: " + feedback); // 피드백 출력
            }

        } catch (IOException e) {
            // 예외 처리: 클라이언트 에러 발생 시 메시지 출력
            System.err.println("Client error: " + e.getMessage());
        }
    }
}
