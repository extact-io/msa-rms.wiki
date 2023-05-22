> RMSアプリケーションのレイヤーやパッケージ構成などはArchUnitのルールとして実装している

## ArchUnitのテストクラス
||クラス|実装内容|
|---|---|---|
|platform-core|[CoreDependencyArchUnitTest](https://github.com/extact-io/msa-rms-platform/blob/main/platform-core/src/test/java/io/extact/msa/rms/platform/core/CoreDependencyArchUnitTest.java) | パッケージ間の依存関係の定義<br>依存許容ライブラリの定義|
|platform-fw|[FwDependencyArchUnitTest](https://github.com/extact-io/msa-rms-platform/blob/main/platform-fw/src/test/java/io/extact/msa/rms/platform/fw/FwDependencyArchUnitTest.java) | レイヤーとレイヤー間の依存関係の定義<br>依存許容ライブラリの定義|
|ui-console|[ConsoleDependencyArchUnitTest](https://github.com/extact-io/msa-rms-ui-console/blob/main/src/test/java/io/extact/msa/rms/console/ConsoleDependencyArchUnitTest.java) | パッケージ間の依存関係の定義<br>依存許容ライブラリの定義|
||[ConsoleLayerDependencyArchUnitTest](https://github.com/extact-io/msa-rms-ui-console/blob/main/src/test/java/io/extact/msa/rms/console/ConsoleLayerDependencyArchUnitTest.java) | レイヤーとレイヤー間の依存関係の定義|
|apigateway|[ApiGatewayDependencyArchUnitTest](https://github.com/extact-io/msa-rms-apigateway/blob/main/src/test/java/io/extact/msa/rms/apigateway/ApiGatewayDependencyArchUnitTest.java) | パッケージ間の依存関係の定義<br>依存許容ライブラリの定義|
||[ApiGatewayLayerDependencyArchUnitTest](https://github.com/extact-io/msa-rms-apigateway/blob/main/src/test/java/io/extact/msa/rms/apigateway/ApiGatewayLayerDependencyArchUnitTest.java) | レイヤーとレイヤー間の依存関係の定義|
|item-service|[RentalItemServiceDependencyArchUnitTest](https://github.com/extact-io/msa-rms-service-item/blob/main/src/test/java/io/extact/msa/rms/item/RentalItemServiceDependencyArchUnitTest.java) | パッケージ間の依存関係の定義<br>依存許容ライブラリの定義|
||[RentalItemLayerDependencyArchUnitTest](https://github.com/extact-io/msa-rms-service-item/blob/main/src/test/java/io/extact/msa/rms/item/RentalItemLayerDependencyArchUnitTest.java) | レイヤーとレイヤー間の依存関係の定義|
|reservation-service|[ReservationServiceDependencyArchUnitTest](https://github.com/extact-io/msa-rms-service-reservation/blob/main/src/test/java/io/extact/msa/rms/reservation/ReservationServiceDependencyArchUnitTest.java) | パッケージ間の依存関係の定義<br>依存許容ライブラリの定義|
||[ReservationLayerDependencyArchUnitTest](https://github.com/extact-io/msa-rms-service-reservation/blob/main/src/test/java/io/extact/msa/rms/reservation/ReservationLayerDependencyArchUnitTest.java) | レイヤーとレイヤー間の依存関係の定義|
||[RentalItemLayerDependencyArchUnitTest](https://github.com/extact-io/msa-rms-service-item/blob/main/src/test/java/io/extact/msa/rms/item/RentalItemLayerDependencyArchUnitTest.java) | レイヤーとレイヤー間の依存関係の定義|
|user-service|[UserAccountServiceDependencyArchUnitTest](https://github.com/extact-io/msa-rms-service-user/blob/main/src/test/java/io/extact/msa/rms/user/UserAccountServiceDependencyArchUnitTest.java) | パッケージ間の依存関係の定義<br>依存許容ライブラリの定義|
||[UserAccountLayerDependencyArchUnitTest](https://github.com/extact-io/msa-rms-service-user/blob/main/src/test/java/io/extact/msa/rms/user/UserAccountLayerDependencyArchUnitTest.java) | レイヤーとレイヤー間の依存関係の定義|
