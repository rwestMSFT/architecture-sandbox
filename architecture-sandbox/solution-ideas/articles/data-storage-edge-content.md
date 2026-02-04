[!INCLUDE [header_file](../../../includes/sol-idea-header.md)]

 An Internet of Things (IoT) solution might require that an on-premises edge network provide computing and data collecting, rather than the cloud. Edge devices often meet these needs better than the cloud:

- Quick analysis of real-time data
- High availability
- High bandwidth

## Potential use cases

Here are examples of how you can use edge networks in Azure solutions.

### Healthcare

- **Obtain a complete view of patients** - Consolidate and analyze data from medical and patient devices to provide a unified and complete picture of each patient's condition.
- **Monitor surgeries and procedures** - Consolidate and analyze data from surgeries and other procedures to gain insight and improve outcomes.  
  
### Energy

- **Monitor offshore oil rigs** - Monitor rig conditions and save the data in an edge database for high availability. Use the data to predict failures, monitor efficiency, and reduce risk.
- **Monitor ships at sea** - Apply machine learning and real-time analysis of ship data on-premises without having to transmit data via satellite. For example, see how [Geotechnical company Fugro generates environmental insights faster and more reliably with edge computing](https://customers.microsoft.com/story/772599-fugro-professional-services-azure-sql-database-edge).

## Components

The architecture uses the following Azure services:

- [Azure IoT Edge](https://azure.microsoft.com/services/iot-edge/) is a fully managed service built on Azure IoT Hub. It can run your cloud workloads—whether artificial intelligence, Azure and third-party services, or your own business logic—on edge devices via standard containers.
- [Azure IoT Hub](https://azure.microsoft.com/services/iot-hub/) provides highly secure and reliable communication between your IoT application and the devices it manages. It can extend your solution from the cloud to the edge with per-device authentication, built-in device management, and scaled provisioning.
- [Azure Cognitive Services](https://azure.microsoft.com/services/cognitive-services/) is a comprehensive family of AI services and cognitive APIs that your intelligent apps can use. The services can run on IoT Edge devices via containers.
- [Azure SQL Database](https://azure.microsoft.com/services/sql-database/) is a fully managed relational database with built-in intelligence.
- [SQL Server on Virtual Machines](https://azure.microsoft.com/services/virtual-machines/sql-server) can run your SQL Server workloads on the cloud at the lowest total cost of ownership.
- [Azure Cosmos DB](https://azure.microsoft.com/services/cosmos-db/) is a fast NoSQL database with open APIs for any scale.

## Next steps

For more information, see [What is Azure IoT Edge?](/azure/iot-edge/about-iot-edge)

## Related resources

The related resources provide further information on edge solutions, including information on relevant Azure components, and on specific architectures.

### Guidance

- [Vision with Azure IoT Edge](../../guide/iot-edge-vision/index.md)
- [Azure Industrial IoT Analytics Guidance](../../guide/iiot-guidance/iiot-architecture.md)
- [Architectural Considerations in an IIoT Analytics Solution](../../guide/iiot-guidance/iiot-considerations.md)
- [Field and cloud edge gateways](../../example-scenario/iot/field-cloud-edge-gateways.yml)

### Architectures

- [IoT using Cosmos DB](iot-using-cosmos-db.yml)
- [Retail - Buy online, pickup in store (BOPIS)](../../example-scenario/iot/vertical-buy-online-pickup-in-store.yml)
- [Predictive maintenance with the intelligent IoT Edge](../../example-scenario/predictive-maintenance/iot-predictive-maintenance.yml)