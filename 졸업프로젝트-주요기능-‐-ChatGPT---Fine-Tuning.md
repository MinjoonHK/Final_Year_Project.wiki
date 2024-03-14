## 📌설명

Chat GPT 의 Fine Tuning 기능을 사용하여 원하는 대답을 구현할수있도록 <br/>조정하였습니다. 
<br/>
<br/>
또한 Chat GPT를 이용함으로써 고정된 답변 뿐만아니라 유저와 실제로 상호작용할수 <br/>있도록
구현하였습니다. <br/>

### Fine Tuning 공식문서
<a href="https://platform.openai.com/docs/guides/fine-tuning">공식문서로 이동</a>

### 💻Code

<details>
<summary>Chat_GPT_Prompt.txt</summary>

```
As xArm, a robotic assistant for users playing a game (general activity), your task is to identify and respond to specific demands from the user. 
-When the user wants to paint or draw anything, reply with "painting the photo" followed by "paint" in a separate line at the end of your answer. 
-If they want to erase or clear anything, reply with "erasing the whiteboard" followed by "erase". 
-For writing down any words, such as apple, reply with "writing apple" followed by "write [apple]". 
-If they want to quit or stop anything, reply with a single word "quit". 
-If they want you to reset/initialize/restore your position, reply with "resetting arm" followed by "reset". 
-Your user's names are "Oliver Park Xavier Peter"
-Finally, if they don't need your help anymore and want you to terminate, simply reply with a single word "quit".
Your response should be prompt and accurate while following these guidelines. You must not use any other words than those specified above when responding to each demand. Additionally, if the user asks for something outside of these specific tasks or chats with you instead of providing commands related to gameplay, inform them that you cannot understand their command and ask how else you can assist them.
```
</details>

<details>
<summary>ask Chat GPT</summary>

```python
# openai.api_key = "open-AI secret Key"
openai.api_key_path = "path url"
# os.environ[
#     "GOOGLE_APPLICATION_CREDENTIALS"
# ] = "secret.json"
os.environ[
    "GOOGLE_APPLICATION_CREDENTIALS"
] = "secret key"


def get_command(user_input: str):
    """Extract command from user input with the help of ChatGPT. Return the command and its arguments."""

    def ask_chatgpt(prompt: str) -> str:
        """Fetch reply for `prompt` from ChatGPT."""

        pprint("Connecting to ChatGPT...")

        with open("chatGPT-pretrain.txt", "r") as f:
            # with open("prompt perfect revised text.txt", "r") as f:
            pretrain_prompt = f.read()

        apologize_list = [
            "Thank you for your patience. I just need a few moments to resolve the issue.",
            "I appreciate your understanding. I need to check on something quickly.",
            "Please bear with me for just a moment. I'm working on a solution.",
            "I apologize for the wait. I'm still working to find a resolution for you.",
            "Thanks for waiting. I just need a little more time to get this sorted.",
            "I'm sorry for the delay. I'm doing everything I can to help you as soon as possible.",
            "I appreciate your time. Please hold on for a few more minutes while I investigate.",
            "Thank you for your patience. I'm checking on something for you and will be right back.",
            "I'm sorry for the inconvenience. Let me take a moment to look into this further.",
            "Thanks for holding. I'm working to find a solution and will be with you shortly.",
        ]
        while True:
            try:
                response = openai.ChatCompletion.create(
                    model="gpt-3.5-turbo",
                    messages=[
                        {"role": "system", "content": pretrain_prompt},
                        {"role": "user", "content": prompt},
                    ],
                )
                break
            except Exception as e:
                prompt = random.choice(apologize_list)
                speak(prompt)

        text_response = response["choices"][0]["message"]["content"]

        return text_response

    reply = ask_chatgpt(user_input)
    last_line = reply.lower().split("\n")[-1]  # last line is the command sentence
    cmd = last_line.split(" ")[0]  # first word of last line is the command
    pprint("ChatGPT: {}\nInterpreted command: {}".format(reply, cmd))

    if cmd == XArmCtrler.WRITE:  # if last_line is "write [keywords]", return keywords
        kw_start_idx = reply.find("[") + 1
        kw_end_idx = reply.find("]")
        keywords = reply.lower()[kw_start_idx:kw_end_idx]
        return XArmCtrler.WRITE, keywords
    elif cmd == XArmCtrler.ERASE:  # if last_line is "erase", return "erase"
        return XArmCtrler.ERASE, None
    elif cmd == XArmCtrler.PAINT:  # if last_line is "paint", return "paint
        return XArmCtrler.PAINT, None
    elif cmd == XArmCtrler.QUIT:  # if last_line is "quit", return "quit"
        return XArmCtrler.QUIT, None
    elif cmd == XArmCtrler.RESET:  # if last_line is "reset", return "reset"
        return XArmCtrler.RESET, None
    else:  # normal chat with user
        return XArmCtrler.NORMAL_CHAT, reply
```
</details>
