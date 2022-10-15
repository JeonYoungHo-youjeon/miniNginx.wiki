# hpp 파일
```
#ifndef DEBUG_HPP
# define DEBUG_HPP

# include <iostream>

# include "Config.hpp"

# define PRINTFUNC std::cout << " <" << __func__ << ">" << std::endl

std::string strrevents(short revents);

#endif
```


파일명과 동일한 이름으로 ifndef 를 한다. 

ifndef 안의 내용은 공백 하나로 들여쓰기한다.

include와 define과 함수 사이에는 각각 줄바꿈을 해준다.

include 안에서 표준 라이브러리와('<iostream>' 등) 유저 디파인 라이브러리도('"config.hpp"' 등) 줄바꿈으로 구별해준다.



# cpp 파일
```
int main()
{
	while (True)
	{
		if (True)
			std::cout << "example" << std::endl;
	}
}
```


탭 사이즈는 4로 한다. space 4개로 tab을 대체하지 않는다.

중괄호는 조건문이나 반복문 옆에 붙여쓰지 않고 아래로 내려서 쓴다. 

조건문이나 반복문안에 코드가 한줄이어도 한줄로 쓰지 않는다.(중괄호는 생략)



# 주석
```
/**
 * @brief exit 하면서 인자로 받은 메세지를 표준 에러로 출력함
 * 
 * @param msg 출력할 메세지
 */
void exit_with_perror(const string& msg)
{
//FIXME: namespace 가 없어서 정상동작하지않음. std:: 붙여줘야함.
	cerr << msg << endl;
	exit(EXIT_FAILURE);
}

// TODO: kevent 를 설정해서 kevent vector 에 넣는 함수 필요. 
void change_events()
{}
```


함수 위에 함수에 대한 설명과 인자, 반환값에 대한 설명을 여러 줄 주석으로 남긴다.

구현할 내용을 빼먹지않도록 함수 이름만 적어놓고 나중에 구현할 내용은 <TODO:>, 에러가 발생하나 나중에 고칠 내용은 <FIXME:> 로 한줄 주석을 ***반드시*** 남긴다.  



# 클래스
```
class Thread 
{
public:
	static void add_thread(Thread *thread);
	static void run_threads();

	int get_initial_fd() const;
	void set_initial_fd(int initialFd);
	int get_index() const;
	void set_index(nfds_t index);

	Thread(int fd, short events);
	virtual ~Thread();

protected:
	short revents();

private:
	virtual bool run() = 0;
	virtual bool timer_run() = 0;

	void waiting_to_running();
	bool kill_last_thread();
	void rm_thread(nfds_t index);
	void realign_threads();

public:
	const bool RUN = true;
	const bool END = false;

protected:
	nfds_t index;

private:
	int initialFd;
	
};
```


클래스 명은 파스칼 표기법을 사용하여 적는다.

getter/setter 는 ***반드시*** 만든다.

하나의 분류 안에서 구분할만한 함수나 변수들이 있는 경우 줄바꿈을 해준다.

클래스 안의 변수/함수의 순서는 아래와 같은 순서로 적는다.
- public 함수
- protected 함수
- private 함수
- public 변수
- protected 변수
- private 변수

static 함수들은 늘 가장 위에 적고, getter/setter 는 구분하여 적는다.



# 함수
```
void exit_with_perror(const string& msg)
{
	cerr << msg << endl;
	exit(EXIT_FAILURE);
}
```


단어와 단어 사이에 _ 를 붙인다.

함수명에 대문자는 사용하지 않고 소문자만 사용한다. 

단, getter/setter의 경우 변수명을 그대로 사용한다. (ex. get_statusCode)

함수가 인자를 받지 않는 경우 void는 생략한다.



# 변수 등
```
int serverSocket;
struct sockaddr_in serverAddr;
const int PRINT_INT = 1;
```


data, value, tmp, ret, i 등 단조로운 변수명은 해당 스코프 안에서만 사용될때에만 한정적으로 사용한다.

첫 단어를 제외한, 나머지 단어의 시작을 대문자로 표시하는 카멜 표기법을 사용한다.

상수와 매크로는 대문자와 언더스코어('_') 만 사용하여 적는다. 가급적 매크로보다는 상수를 사용한다.




