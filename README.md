problem:if any item is lost in clg then it is very diff to find it and we are having a fear of being lost 
soln: this website helps in find the item lost where it is 
features:blocking from getting into others hand->once if anyone found your object and uploads in website then a otp is generated to the phone no of person who lost by otp verefication 
# campus-lost-found
import random
import streamlit as st

st.set_page_config(page_title="Campus Lost & Found + Help Desk", page_icon="🎒")
st.title("🎒 Campus Lost & Found + Help Desk")
st.caption("Post lost/found items, search, claim with a code, and raise help-desk requests.")

# Sample data shown when the app first opens
if "lost_items" not in st.session_state:
    st.session_state.lost_items = [
        {
            "id": 1,
            "title": "Black water bottle",
            "kind": "Found",
            "category": "Bottle",
            "location": "Library, 2nd floor",
            "description": "Black steel bottle with a blue sticker.",
            "contact": "Library desk",
            "code": "1234",
            "status": "Available",
            "photo": None,
        },
        {
            "id": 2,
            "title": "Blue umbrella",
            "kind": "Lost",
            "category": "Umbrella",
            "location": "CSE Block entrance",
            "description": "Dark blue foldable umbrella, lost on Monday.",
            "contact": "Kashyap",
            "code": "5678",
            "status": "Available",
            "photo": None,
        },
    ]

if "help_tickets" not in st.session_state:
    st.session_state.help_tickets = [
        {
            "id": 1,
            "name": "Demo Student",
            "category": "Wi-Fi",
            "issue": "Wi-Fi not working in hostel Block A",
            "status": "Open",
        }
    ]

tab_browse, tab_post, tab_claim, tab_help = st.tabs(
    ["🔍 Search Items", "➕ Post Item", "✅ Claim Item", "🛠️ Help Desk"]
)

# ---------------- Search ----------------
with tab_browse:
    st.subheader("Search lost & found items")
    search = st.text_input("Search by name, category or location", placeholder="e.g. bottle")
    kind_filter = st.selectbox("Show", ["All", "Lost", "Found"])

    found_any = False
    for item in st.session_state.lost_items:
        text = f"{item['title']} {item['category']} {item['location']}".lower()
        if search.lower() not in text:
            continue
        if kind_filter != "All" and item["kind"] != kind_filter:
            continue

        found_any = True
        with st.container(border=True):
            st.markdown(f"### {item['title']}  ·  {item['kind']}")
            st.write(f"**Category:** {item['category']}")
            st.write(f"**Location:** {item['location']}")
            st.write(f"**Description:** {item['description']}")
            st.write(f"**Contact:** {item['contact']}")
            st.write(f"**Status:** {item['status']}")
            st.write(f"**Item ID:** {item['id']}")
            if item["photo"]:
                st.image(item["photo"], width=220)

    if not found_any:
        st.info("No items match your search.")

# ---------------- Post ----------------
with tab_post:
    st.subheader("Post a lost or found item")
    with st.form("post_form"):
        title = st.text_input("Item name *", placeholder="e.g. Black wallet")
        kind = st.selectbox("Type", ["Found", "Lost"])
        category = st.selectbox(
            "Category",
            ["Wallet", "ID Card", "Bottle", "Umbrella", "Electronics", "Keys", "Other"],
        )
        location = st.text_input("Location *", placeholder="e.g. Canteen")
        description = st.text_area("Description", placeholder="Colour, marks, any detail...")
        contact = st.text_input("Your name / contact *")
        photo = st.file_uploader("Photo (optional)", type=["png", "jpg", "jpeg"])
        submitted = st.form_submit_button("Post Item")

    if submitted:
        if not title or not location or not contact:
            st.error("Please fill item name, location and contact.")
        else:
            code = str(random.randint(1000, 9999))
            new_item = {
                "id": len(st.session_state.lost_items) + 1,
                "title": title,
                "kind": kind,
                "category": category,
                "location": location,
                "description": description or "No description given.",
                "contact": contact,
                "code": code,
                "status": "Available",
                "photo": photo.getvalue() if photo else None,
            }
            st.session_state.lost_items.append(new_item)
            st.success(f"Item posted! Your claim code is: {code}")
            st.warning("Save this code. The owner must enter it in the Claim tab to claim the item.")

# ---------------- Claim ----------------
with tab_claim:
    st.subheader("Claim an item")
    st.write("Demo tip: the black water bottle (Item ID 1) has claim code **1234**.")

    available = [i for i in st.session_state.lost_items if i["status"] == "Available"]
    if not available:
        st.info("No items are available to claim right now.")
    else:
        labels = [f"{i['id']} - {i['title']} ({i['kind']})" for i in available]
        choice = st.selectbox("Select item", labels)
        your_name = st.text_input("Your name")
        entered_code = st.text_input("Enter claim code", type="password")

        if st.button("Claim"):
            item_id = int(choice.split(" - ")[0])
            item = next(i for i in st.session_state.lost_items if i["id"] == item_id)
            if not your_name:
                st.error("Please enter your name.")
            elif entered_code == item["code"]:
                item["status"] = f"Claimed by {your_name}"
                st.success(f"Success! '{item['title']}' is now marked as claimed by {your_name}.")
                st.balloons()
            else:
                st.error("Wrong claim code. Please check with the person who posted the item.")

# ---------------- Help Desk ----------------
with tab_help:
    st.subheader("Campus Help Desk")
    with st.form("help_form"):
        name = st.text_input("Your name *")
        category = st.selectbox(
            "Problem type", ["Wi-Fi", "Hostel", "Classroom", "Transport", "Other"]
        )
        issue = st.text_area("Describe your problem *")
        help_submitted = st.form_submit_button("Submit Request")

    if help_submitted:
        if not name or not issue:
            st.error("Please enter your name and describe the problem.")
        else:
            st.session_state.help_tickets.append(
                {
                    "id": len(st.session_state.help_tickets) + 1,
                    "name": name,
                    "category": category,
                    "issue": issue,
                    "status": "Open",
                }
            )
            st.success("Help-desk request submitted!")

    st.markdown("### All requests")
    for ticket in st.session_state.help_tickets:
        with st.container(border=True):
            st.write(f"**#{ticket['id']} · {ticket['category']}** — {ticket['status']}")
            st.write(ticket["issue"])
            st.caption(f"Raised by {ticket['name']}")
            if ticket["status"] == "Open":
                if st.button("Mark Resolved", key=f"resolve_{ticket['id']}"):
                    ticket["status"] = "Resolved"
                    st.rerun()
