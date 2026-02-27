# digital-safety-site
import streamlit as st
from openai import OpenAI
import os

st.title("⚖️ AI Legal Case Brief Generator")

api_key = st.text_input("Enter your OpenAI API Key:", type="password")

if api_key:
    client = OpenAI(api_key=api_key)

    case_text = st.text_area("Paste the court judgment here:")

    if st.button("Generate Case Brief"):
        if case_text:
            with st.spinner("Analyzing..."):
                response = client.chat.completions.create(
                    model="gpt-4o-mini",
                    messages=[
                        {
                            "role": "user",
                            "content": f"""
                            Summarize this legal case into:
                            1. Facts
                            2. Legal Issue
                            3. Rule of Law
                            4. Analysis
                            5. Judgment

                            Case:
                            {case_text}
                            """
                        }
                    ]
                )

                st.subheader("📄 Case Brief")
                st.write(response.choices[0].message.content)
