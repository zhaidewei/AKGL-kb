State的meta data，包括了名字和redistribution属性。

来源：

<https://github.com/apache/flink/blob/master/flink-core-api/src/main/java/org/apache/flink/api/common/state/StateDeclaration.java#L27>

```java
package org.apache.flink.api.common.state;

import org.apache.flink.annotation.Experimental;

import java.io.Serializable;

/** {@link StateDeclaration} represents a declaration of the specific state used. */
@Experimental
public interface StateDeclaration extends Serializable {

    /** Get the name of this state. */
    String getName();

    /**
     * Get the {@link RedistributionMode} of this state. More details see the doc of {@link
     * RedistributionMode}.
     */
    RedistributionMode getRedistributionMode();

    /**
     * {@link RedistributionMode} is used to indicate whether this state supports redistribution
     * between partitions and how to redistribute this state during rescaling.
     */
    @Experimental
    enum RedistributionMode {
        /**
         * Not supports redistribution.
         *
         * <p>For example : KeyedState is bind to a specific keyGroup, so it is can't support
         * redistribution between partitions.
         */
        NONE,

        /**
         * This state can be safely redistributed between different partitions, and the specific
         * redistribution strategy is determined by the state itself.
         *
         * <p>For example: ListState's redistribution algorithm is determined by {@link
         * ListStateDeclaration.RedistributionStrategy}.
         */
        REDISTRIBUTABLE,

        /**
         * States are guranteed to be identical in different partitions, thus redistribution is not
         * a problem.
         */
        IDENTICAL
    }
}
```
