import streamlit as st
import pandas as pd
import numpy as np
import plotly.express as px
from fpdf import FPDF
import tempfile, os

# =============================
# App Title & Instructions
# =============================
st.title("📊 Marketing ROI Simulation App")

with st.expander("📖 How to Use This App"):
    st.markdown("""
    Welcome to the **Marketing ROI Simulation App** 🎉  

    ### Steps to Use:
    1. **Enter Inputs in the Sidebar** → Fill in channel budgets, conversion rates, and ARPC (Average Revenue per Customer).  
    2. **View Scenarios** → The app calculates ROI for **Expected, Best, and Worst Case**.  
    3. **Explore Graphs** → ROI comparisons, spend distribution, sensitivity analysis, and risk (Monte Carlo).  
    4. **Download Reports** → Export results as **CSV or PDF with charts**.  

    💡 *Tip: Adjust values to instantly see updated results!*
    """)

st.sidebar.header("📌 Quick Instructions")
st.sidebar.info("""
1. Enter inputs.  
2. Review ROI results.  
3. Explore charts.  
4. Download report.  
""")

# =============================
# Sidebar Inputs
# =============================
st.sidebar.header("🔢 Input Parameters")

channels = ["Google Ads", "Meta Ads", "Email Marketing"]
inputs = {}

for ch in channels:
    st.sidebar.subheader(ch)
    budget = st.sidebar.number_input(f"{ch} Budget ($)", 100, 100000, 5000, step=500)
    conv = st.sidebar.slider(f"{ch} Conversion Rate (%)", 0.1, 20.0, 5.0, step=0.1)
    arpc = st.sidebar.number_input(f"{ch} Avg Revenue per Customer ($)", 10, 1000, 200, step=10)
    inputs[ch] = {"budget": budget, "conv": conv / 100, "arpc": arpc}

# =============================
# Scenario Calculations
# =============================
def calc_roi(budget, conv, arpc, factor=1.0):
    customers = (budget / 10) * (conv * factor)  # assume $10 cost per lead
    revenue = customers * arpc
    roi = ((revenue - budget) / budget) * 100
    return revenue, roi

results = {"Scenario": [], "Revenue": [], "ROI": []}

factors = {"Expected": 1.0, "Best": 1.2, "Worst": 0.8}
for sc, fac in factors.items():
    total_budget = sum(c["budget"] for c in inputs.values())
    total_rev = 0
    for c in inputs.values():
        rev, _ = calc_roi(c["budget"], c["conv"], c["arpc"], fac)
        total_rev += rev
    roi = ((total_rev - total_budget) / total_budget) * 100
    results["Scenario"].append(sc)
    results["Revenue"].append(total_rev)
    results["ROI"].append(roi)

df = pd.DataFrame(results)
st.subheader("📈 ROI Results by Scenario")
st.dataframe(df)

# =============================
# Graphs
# =============================
fig1 = px.bar(df, x="Scenario", y="ROI", color="Scenario", title="ROI by Scenario")
st.plotly_chart(fig1, use_container_width=True)

spend_data = pd.DataFrame({
    "Channel": list(inputs.keys()),
    "Spend": [c["budget"] for c in inputs.values()]
})
fig2 = px.pie(spend_data, names="Channel", values="Spend", title="Channel Spend Distribution")
st.plotly_chart(fig2, use_container_width=True)

fig3 = px.bar(df, x="Scenario", y="Revenue", color="Scenario", title="Revenue by Scenario")
st.plotly_chart(fig3, use_container_width=True)

# Sensitivity Analysis
conv_rates = np.linspace(0.01, 0.2, 20)
roi_list = []
for r in conv_rates:
    rev, roi = calc_roi(10000, r, 200)  # fixed spend
    roi_list.append(roi)
sens = pd.DataFrame({"Conversion Rate": conv_rates*100, "ROI": roi_list})
fig4 = px.line(sens, x="Conversion Rate", y="ROI", title="Sensitivity: ROI vs Conversion Rate")
st.plotly_chart(fig4, use_container_width=True)

# =============================
# Monte Carlo Simulation
# =============================
st.subheader("🎲 Monte Carlo ROI Simulation (Uncertainty Analysis)")
N = 5000
sim_rois = []
for _ in range(N):
    total_budget = sum(c["budget"] for c in inputs.values())
    total_rev = 0
    for c in inputs.values():
        conv = np.random.normal(c["conv"], 0.01)  # uncertainty ±1%
        arpc = np.random.normal(c["arpc"], 10)
        rev, _ = calc_roi(c["budget"], conv, arpc)
        total_rev += rev
    roi = ((total_rev - total_budget) / total_budget) * 100
    sim_rois.append(roi)

sim_df = pd.DataFrame({"ROI": sim_rois})
fig5 = px.histogram(sim_df, x="ROI", nbins=50, title="Monte Carlo ROI Distribution")
st.plotly_chart(fig5, use_container_width=True)
st.write(f"Mean ROI: {np.mean(sim_rois):.2f}%, Std Dev: {np.std(sim_rois):.2f}%")

# =============================
# Export Options
# =============================
st.subheader("📥 Export Results")

# CSV
csv = df.to_csv(index=False).encode("utf-8")
st.download_button("⬇️ Download Results (CSV)", data=csv, file_name="roi_results.csv", mime="text/csv")

# PDF Report
if st.button("⬇️ Generate PDF Report"):
    pdf = FPDF()
    pdf.add_page()
    pdf.set_font("Arial", "B", 16)
    pdf.cell(200, 10, "Marketing ROI Simulation Report", ln=True, align="C")

    pdf.set_font("Arial", size=12)
    for i in range(len(df)):
        pdf.cell(200, 10, f"{df['Scenario'][i]} - Revenue: ${df['Revenue'][i]:.2f}, ROI: {df['ROI'][i]:.2f}%", ln=True)

    mean_roi, std_roi = np.mean(sim_rois), np.std(sim_rois)
    pdf.ln(10)
    pdf.multi_cell(0, 10, f"Monte Carlo Simulation:\nMean ROI: {mean_roi:.2f}%\nStd Dev: {std_roi:.2f}%")

    tmp_file = tempfile.NamedTemporaryFile(delete=False, suffix=".pdf")
    pdf.output(tmp_file.name)
    with open(tmp_file.name, "rb") as f:
        st.download_button("📑 Download PDF Report", data=f, file_name="roi_report.pdf", mime="application/pdf")
    os.unlink(tmp_file.name)
