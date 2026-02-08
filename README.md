# disease-spread-model
 A Python-based simulation of infectious disease spread using the SIR epidemiological model.
import matplotlib.pyplot as plt

# -------------------------------
# PARAMETERS (you can tweak these)
# -------------------------------
population = 1000
initial_infected = 5
initial_recovered = 0

infection_rate = 0.3     # probability of transmission
recovery_rate = 0.1      # probability of recovery
days = 160

# -------------------------------
# INITIAL VALUES
# -------------------------------
susceptible = population - initial_infected - initial_recovered
infected = initial_infected
recovered = initial_recovered

S = [susceptible]
I = [infected]
R = [recovered]

# -------------------------------
# SIR MODEL SIMULATION
# -------------------------------
for day in range(days):
    new_infections = (infection_rate * susceptible * infected) / population
    new_recoveries = recovery_rate * infected

    susceptible -= new_infections
    infected += new_infections - new_recoveries
    recovered += new_recoveries

    S.append(susceptible)
    I.append(infected)
    R.append(recovered)

# -------------------------------
# GRAPH RESULTS
# -------------------------------
plt.figure()
plt.plot(S, label="Susceptible")
plt.plot(I, label="Infected")
plt.plot(R, label="Recovered")

plt.xlabel("Days")
plt.ylabel("Number of People")
plt.title("Disease Spread Simulation (SIR Model)")
plt.legend()
plt.show()
