To get your **Review Hero** app running with the real AI brain, you’ll want to paste this updated version into your streamlit_app.py file on GitHub.
I’ve included the **Groq integration** and added a **Tone Selector** to make the tool more professional for your Micro-SaaS.
### The Updated Code
```python
import streamlit as st
from groq import Groq

# 1. Initialize the Groq client using your Streamlit Secrets
# Make sure you've added GROQ_API_KEY to your Streamlit App Settings!
try:
    client = Groq(api_key=st.secrets["GROQ_API_KEY"])
except Exception as e:
    st.error("Missing API Key. Please add GROQ_API_KEY to your Streamlit Secrets.")

st.set_page_config(page_title="Review Hero AI", page_icon="🚀")

st.title("🚀 Review Hero AI")
st.subheader("Generate professional responses in seconds")

import streamlit as st
from groq import Groq
from st_copy_to_clipboard import st_copy_to_clipboard

# 1. PAGE SETUP & BEAUTIFICATION
st.set_page_config(page_title="Review Hero Pro", page_icon="🚀")

st.markdown("""
    <style>
    .main { background-color: #f5f7f9; }
    .stButton>button { width: 100%; border-radius: 5px; height: 3em; background-color: #ff4b4b; color: white; font-weight: bold; }
    header {visibility: hidden;}
    </style>
    """, unsafe_content_allowed=True)

st.title("🚀 Review Hero Pro")
st.write("Turn grumpy reviews into great impressions instantly.")

# 2. GET API KEY FROM SECRETS
try:
    client = Groq(api_key=st.secrets["GROQ_API_KEY"])
except Exception:
    st.error("Please add your GROQ_API_KEY to Streamlit Secrets!")

# 3. USER INPUTS
review_text = st.text_area("Paste the customer review here:", placeholder="Example: The food was cold and the waiter was rude...")
tone = st.selectbox("Choose a response tone:", ["Professional", "Friendly", "Witty", "Apologetic"])

# 4. GENERATION LOGIC
if st.button("Generate Perfect Response"):
    if review_text:
        with st.spinner('AI is thinking...'):
            completion = client.chat.completions.create(
                model="llama3-8b-8192",
                messages=[
                    {"role": "system", "content": f"You are a world-class customer success manager. Write a {tone} response to this review."},
                    {"role": "user", "content": review_text}
                ],
            )
            response = completion.choices[0].message.content
            st.success("Done!")
            st.write(response)
            st_copy_to_clipboard(response)
            st.balloons()
    else:
        st.warning("Please paste a review first!")

# 5. THE MONEY SECTION
st.markdown("---")
st.subheader("☕ Support the Project")
st.write("If this tool helps your business, consider supporting the developer!")
pay_link = "https://www.buymeacoffee.com/yourusername" # <--- REPLACE THIS WITH YOUR LINK
st.markdown(f'<a href="{pay_link}" target="_blank"><button style="width: 100%; background-color: #FFDD00; color: black; padding: 10px; border-radius: 10px; font-weight: bold; border: none; cursor: pointer;">💛 Buy Me a Coffee</button></a>', unsafe_content_allowed=True)

