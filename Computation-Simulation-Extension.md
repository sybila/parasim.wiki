## Description

The extension provides ODE simulation. The provided services are placed in `ApplicationScope`, the configuration is placed in `ComputationScope`.

## Maven Dependency

    <dependency>
        <groupId>org.sybila.parasim.extension</groupId>
        <artifactId>computation-simulation-impl</artifactId>
        <version>${parasim.version}</version>
    </dependency>

## Usage

    public class MyClass {
        @Inject
        private AdaptiveStepSimulator simulator;
        @Inject
        private AdaptiveStepConfiguration configuration;
    
        public void main(DataBlock trajectories) {
            SimulatedDataBlock simulated = simulator.simulate(configuration, trajectories);
            ...
        }
    }