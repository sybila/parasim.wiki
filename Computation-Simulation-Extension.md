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

        @Provide
        @SimulationSpace
        private OrthogonalSpace simulationSpace;
        @Provide
        private PrecisionConfiguration precisionConfiguration;

        @Inject
        private AdaptiveStepSimulator simulator;
        @Inject
        private AdaptiveStepConfiguration configuration;
    
        public void main(DataBlock trajectories) {
            SimulatedDataBlock simulated = simulator.simulate(configuration, trajectories);
            ...
        }
    }

## Configuration

| Property                          | Type                | 
| ------                            | ------              |
| odepkgFunction                    | [OdePkgEngineFactory](https://github.com/sybila/parasim/blob/master/extensions/computation-simulation-impl/src/main/java/org/sybila/parasim/computation/simulation/octave/OdePkgEngineFactory.java) |
| lsodeIntegrationMethod            | [LsodeEngineFactory.IntegrationMethod](https://github.com/sybila/parasim/blob/master/extensions/computation-simulation-impl/src/main/java/org/sybila/parasim/computation/simulation/octave/LsodeEngineFactory.java): `adams`, **nonstiff**, `bdf`, `stiff` |