# Spot fleet

**EC2 Spot Fleet** is a service that allows you to manage a **collection of EC2 Spot Instances** (and optionally On-Demand instances) to meet specific capacity requirements for your workloads. Spot Fleet helps you automate the provisioning, scaling, and management of Spot Instances, while offering cost savings compared to On-Demand instances.

#### **Key Features of EC2 Spot Fleet**

1. **Automated Provisioning**: Spot Fleet allows you to define a **desired capacity** in terms of the number of EC2 instances, and it automatically provisions and manages the fleet using a mix of **Spot Instances** and **On-Demand Instances**. The fleet will scale as needed to meet your capacity and pricing preferences.
2. **Multi-Region Support**: Spot Fleet can span **multiple Availability Zones** and even **multiple regions**. This helps improve fault tolerance and availability of your workloads, as instances can be provisioned across different zones or regions based on the best available capacity and price.
3. **Instance Types Flexibility**: You can request a **variety of instance types** to meet your specific workload requirements, allowing Spot Fleet to select the optimal instance type based on available capacity and cost at the time.
4. **Price Flexibility**: Spot Fleet enables you to define your **maximum price** for the Spot Instances, which can be dynamically adjusted depending on your budget and pricing preferences.
5. **Automatic Scaling and Replacement**: Spot Fleet automatically adjusts the number of instances based on the specified **desired capacity** and will replace terminated Spot Instances when capacity is available. This ensures that you have the necessary compute resources even if Spot Instances are interrupted.
6. **Diverse Instance Pools**: Spot Fleet can use multiple instance types or families, giving you flexibility in terms of instance characteristics such as CPU, memory, and network performance.
7. **Allocation Strategies**:
   * **Capacity Optimized**: Prioritizes allocating instances from the **most available** capacity pools to minimize interruptions.
   * **Lowest Price**: Prioritizes the least expensive Spot Instances, which may increase the risk of interruptions.
   * **Diversified**: Uses a **mix of instance types and availability zones**, balancing cost and availability.
   * **Maintain**: Ensures a steady capacity by replacing terminated Spot Instances, even if it results in using a mix of On-Demand and Spot Instances.

#### **Spot Fleet Request Types**

Spot Fleet allows you to choose between the following request types:

1. **Spot Instances Only**: All instances in the fleet are Spot Instances.
2. **On-Demand and Spot Instances**: The fleet includes a mix of Spot and On-Demand instances based on your needs, balancing cost and availability.

#### [**Spot Fleet Weighting**](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-fleet-instance-weighting.html)

Spot Fleet weighting allows you to allocate capacity **differently** across instance types and families within the fleet. Each instance type can be assigned a **weight** based on the desired capacity for that instance. Spot Fleet will use these weights to prioritize instances when fulfilling the fleet request.

**How Spot Fleet Weighting Works**

* Each **instance type** within the Spot Fleet request can be assigned a **weight**, which helps determine how much **capacity** Spot Fleet should provision for that instance type. The weight is relative to other instance types in the fleet.
* **Higher weights** mean Spot Fleet will prioritize provisioning more of that instance type, while **lower weights** mean fewer instances of that type will be provisioned.

