# ========================================
# CLASS DEFINITIONS
# ========================================

class Starship:
    def __init__(self, name, fuel):
        self.name = name
        self.fuel = fuel

        # The Starship object stores CrewMember objects.
        self.crew = []

    def status(self):
        return (
            f"{self.name} currently has {self.fuel}% fuel remaining "
            f"and {len(self.crew)} crew members."
        )

    def add_crew_member(self, crew_member):
        # This changes the Starship object's state.
        self.crew.append(crew_member)

        # This reads information from a CrewMember object.
        return f"{crew_member.name} has joined the {self.name}."

    def report_crew(self):
        print(f"\n===== {self.name.upper()} CREW REPORT =====")

        # The Starship object calls a method on each CrewMember object.
        for crew_member in self.crew:
            print(crew_member.report())


class CrewMember:
    def __init__(self, name, role):
        self.name = name
        self.role = role

    def report(self):
        return f"{self.name} serves as the ship's {self.role}."


# ========================================
# FUNCTION DEFINITIONS
# ========================================

def get_fuel_status(fuel_amount):
    if fuel_amount >= 50:
        return "Good"
    elif fuel_amount >= 20:
        return "Low"
    else:
        return "Critical"


# ========================================
# MAIN PROGRAM
# ========================================

print("================================")
print("      STARSHIP VOYAGER LOG")
print("================================")


# ===== STARTING FUEL CHECK =====

fuel = int(input("Captain, enter the fuel level from 0 to 100: "))

if fuel < 0:
    fuel = 0
    print("Fuel cannot be below 0. Fuel was set to 0.")
elif fuel > 100:
    fuel = 100
    print("Fuel cannot be above 100. Fuel was set to 100.")


# Create the Starship object.

ship = Starship("Voyager", fuel)

print()
print("Scanning fuel reserves...")

if fuel < 20:
    fuel_status = "critical"
    mission_action = "refuel"
elif fuel < 50:
    fuel_status = "low"
    mission_action = "change course"
else:
    fuel_status = "sufficient"
    mission_action = "continue mission"

print()
print("Fuel Status:", fuel_status)

if mission_action == "refuel":
    print(
        "RED ALERT: The Voyager begins searching "
        "for a refueling station."
    )
elif mission_action == "change course":
    print(
        "CAUTION: The Voyager changes course "
        "toward the nearest station."
    )
else:
    print(
        "ALL SYSTEMS NORMAL: "
        "The Voyager continues its mission."
    )

print()
print(ship.status())


# ===== WEEK 12 CLASS GATE =====
# Create CrewMember objects.

nova = CrewMember("Nova", "Captain")
vega = CrewMember("Vega", "Engineer")
orion = CrewMember("Orion", "Pilot")


# ===== WEEK 13 OBJECT INTERACTION GATE =====
# The Starship object interacts with CrewMember objects.

print("\n===== ADDING CREW TO VOYAGER =====")

print(ship.add_crew_member(nova))
print(ship.add_crew_member(vega))
print(ship.add_crew_member(orion))

# The ship now contains three CrewMember objects.
print("Total Crew Members:", len(ship.crew))

# Starship.report_crew() calls CrewMember.report().
ship.report_crew()


# ===== MISSION SCHEDULER =====

missions = int(input("\nHow many missions are scheduled today? "))

if missions < 0:
    missions = 0
    print(
        "The number of missions cannot be negative. "
        "Missions were set to 0."
    )

fuel_used = 0
distance_traveled = 0

for mission in range(missions):
    if fuel_used + 5 > fuel:
        print(
            "WARNING: Not enough fuel "
            "for additional missions."
        )
        break

    print("Mission", mission + 1, "completed.")

    fuel_used += 5
    distance_traveled += 5

fuel_remaining = fuel - fuel_used

# Update the Starship object's fuel after the missions.
ship.fuel = fuel_remaining


# ===== MISSION REPORT =====

print()
print("===== MISSION REPORT =====")
print("Total Fuel Used:", fuel_used)
print("Fuel Remaining:", fuel_remaining)
print(
    "Distance Traveled:",
    distance_traveled,
    "light years"
)

status = get_fuel_status(fuel_remaining)

print("Fuel Condition:", status)


# ===== SHIP LOG ANALYZER =====

print("\n===== SHIP LOG ANALYZER =====")

ship_log = input("Enter ship log entry: ").strip()

if ship_log == "":
    print("ERROR: Ship log cannot be empty.")
else:
    words = ship_log.split()

    print("Word Count:", len(words))
    print("First Word:", words[0])

    if "warning" in ship_log.lower():
        print("WARNING DETECTED: ACTION REQUIRED.")
    else:
        print("LOG STATUS: NORMAL")


# ===== WEEK 11 DICTIONARY GATE =====
# Build the registry from the CrewMember objects stored in the ship.

crew_registry = {}

for member in ship.crew:
    crew_registry[member.name] = member.role

print("\n===== CREW REGISTRY =====")

crew_name = input("Enter crew name: ").strip().title()

if crew_name in crew_registry:
    print("Registry result:")
    print(
        crew_name + "'s role is:",
        crew_registry[crew_name]
    )
else:
    print("ERROR: Crew member is not registered.")


# ===== FINAL STARSHIP STATUS =====

print("\n===== FINAL STARSHIP STATUS =====")
print(ship.status())
print(
    "Distance Traveled:",
    distance_traveled,
    "light years"
)
print("Fuel Condition:", status)
print("End of Voyager Report.")
