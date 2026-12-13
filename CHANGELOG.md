# Changelog

## [9.3.3](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v9.3.2...v9.3.3) (2026-12-13)


### Chores

* **deps:** lock file maintenance ([#234](https://github.com/pelotech/terraform-foundation-aws-stack/issues/234)) ([5ab356d](https://github.com/pelotech/terraform-foundation-aws-stack/commit/5ab356da8c82143211e1c8bc52f74b50b57a6288))
* **deps:** update googleapis/release-please-action digest to 668c1de ([#235](https://github.com/pelotech/terraform-foundation-aws-stack/issues/235)) ([d693cb4](https://github.com/pelotech/terraform-foundation-aws-stack/commit/d693cb4bb0f44f6cb09a80d66b82878327afc487))
* **deps:** update pre-commit hooks ([#232](https://github.com/pelotech/terraform-foundation-aws-stack/issues/232)) ([5083ded](https://github.com/pelotech/terraform-foundation-aws-stack/commit/5083ded3c8aad5194546903cffe91c2cfba78e11))
* **deps:** update terraform terraform-aws-modules/iam/aws to v6.12.0 ([#233](https://github.com/pelotech/terraform-foundation-aws-stack/issues/233)) ([b95712a](https://github.com/pelotech/terraform-foundation-aws-stack/commit/b95712ab670865d7f7c5828433d1b073010cccb3))
* **deps:** update terraform-aws-modules/eks ([#187](https://github.com/pelotech/terraform-foundation-aws-stack/issues/187)) ([0b29946](https://github.com/pelotech/terraform-foundation-aws-stack/commit/0b29946dd2953dd656e30f04ec4d030f7cd8fb89))


### Docs

* fix tfdocs ([c394c56](https://github.com/pelotech/terraform-foundation-aws-stack/commit/c394c569b4789e955e8c80b9290ddb7dfa34307b))

## [9.3.2](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v9.3.1...v9.3.2) (2026-11-30)


### Bug Fixes

* **nat:** mark fck-nat's open egress as accepted for Trivy ([#227](https://github.com/pelotech/terraform-foundation-aws-stack/issues/227)) ([c219857](https://github.com/pelotech/terraform-foundation-aws-stack/commit/c219857d2d4df6163e84a2f9a49f7ac51bc12ca1))


### Chores

* **config:** migrate Renovate config ([#218](https://github.com/pelotech/terraform-foundation-aws-stack/issues/218)) ([a9a67a7](https://github.com/pelotech/terraform-foundation-aws-stack/commit/a9a67a794deb184c3832a2e7b52fa436a88cf722))
* **deps:** bump flake-parts from `024633c` to `ea2630b` ([#217](https://github.com/pelotech/terraform-foundation-aws-stack/issues/217)) ([b4420dc](https://github.com/pelotech/terraform-foundation-aws-stack/commit/b4420dc119dcb7721a45d88a14fc7c9223edb387))
* **deps:** bump nixpkgs from `31ecbac` to `0bb8272` ([#226](https://github.com/pelotech/terraform-foundation-aws-stack/issues/226)) ([97653d2](https://github.com/pelotech/terraform-foundation-aws-stack/commit/97653d2ecf735adc486a8e1265c9ac0a93029e19))
* **deps:** update cachix/install-nix-action action to v32 ([#225](https://github.com/pelotech/terraform-foundation-aws-stack/issues/225)) ([8d40342](https://github.com/pelotech/terraform-foundation-aws-stack/commit/8d40342edb23d939b8f1a2e4a49b0b4b4d69618d))
* **deps:** update github-actions ([#231](https://github.com/pelotech/terraform-foundation-aws-stack/issues/231)) ([a33add8](https://github.com/pelotech/terraform-foundation-aws-stack/commit/a33add8aecc43d3f760caf54d194e5a3dce74cd8))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.109.5 ([#215](https://github.com/pelotech/terraform-foundation-aws-stack/issues/215)) ([4650329](https://github.com/pelotech/terraform-foundation-aws-stack/commit/46503294ac9dff6c188e52851de1c6d81705368a))
* **deps:** update pre-commit hook kjanat/actionlint to v1.17.1 ([#213](https://github.com/pelotech/terraform-foundation-aws-stack/issues/213)) ([e1eb4ba](https://github.com/pelotech/terraform-foundation-aws-stack/commit/e1eb4bac58d7b20040d0a27eddebdf32f4d958ea))
* **deps:** update terraform terraform-aws-modules/iam/aws to v6.11.3 ([#220](https://github.com/pelotech/terraform-foundation-aws-stack/issues/220)) ([79bc22b](https://github.com/pelotech/terraform-foundation-aws-stack/commit/79bc22bc17101eb1558baf66fde1040ebdee04ef))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v5.18.0 ([#219](https://github.com/pelotech/terraform-foundation-aws-stack/issues/219)) ([1e5b3aa](https://github.com/pelotech/terraform-foundation-aws-stack/commit/1e5b3aa403e083d3fa8ebee4016807a13734243f))
* **deps:** update terraform terraform-aws-modules/vpc/aws to v6.9.0 ([#221](https://github.com/pelotech/terraform-foundation-aws-stack/issues/221)) ([58b35fb](https://github.com/pelotech/terraform-foundation-aws-stack/commit/58b35fb0b74104256aabb9962cca0b153f2ab844))
* **renovate:** group GitHub Actions and pre-commit hook updates ([#230](https://github.com/pelotech/terraform-foundation-aws-stack/issues/230)) ([b156ce8](https://github.com/pelotech/terraform-foundation-aws-stack/commit/b156ce856507f352d6295bcdbe165edf2651d3f2))

## [9.3.1](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v9.3.0...v9.3.1) (2026-11-06)


### Bug Fixes

* apply pre_bootstrap_user_data to AL2023 node groups as a cloud-init shell part ([#210](https://github.com/pelotech/terraform-foundation-aws-stack/issues/210)) ([bdd133f](https://github.com/pelotech/terraform-foundation-aws-stack/commit/bdd133f0e68c161af4533678799ba3a902997478))


### Chores

* **deps:** bump nixpkgs from `02c087f` to `31ecbac` ([#209](https://github.com/pelotech/terraform-foundation-aws-stack/issues/209)) ([83a2393](https://github.com/pelotech/terraform-foundation-aws-stack/commit/83a2393e9e9b280593472f44cb41b076be8b06c7))
* **deps:** update pre-commit hook zizmorcore/zizmor-pre-commit to v1.32.0 ([#208](https://github.com/pelotech/terraform-foundation-aws-stack/issues/208)) ([1c4336a](https://github.com/pelotech/terraform-foundation-aws-stack/commit/1c4336ab6cc737bc0b15f3876177a4cc32923333))

## [9.3.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v9.2.0...v9.3.0) (2026-10-30)


### Features

* expose include_oidc_root_ca_thumbprint for stacks that plan without internet access ([#206](https://github.com/pelotech/terraform-foundation-aws-stack/issues/206)) ([538cb49](https://github.com/pelotech/terraform-foundation-aws-stack/commit/538cb4955eb7acab7b200d14504ba6d2c4bf5c88))


### Chores

* **deps:** bump nixpkgs from `55bfb4d` to `02c087f` ([#204](https://github.com/pelotech/terraform-foundation-aws-stack/issues/204)) ([ebb032c](https://github.com/pelotech/terraform-foundation-aws-stack/commit/ebb032ce98ab2d3f821ced5d56413d1d78b80d64))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.109.4 ([#205](https://github.com/pelotech/terraform-foundation-aws-stack/issues/205)) ([396ca0b](https://github.com/pelotech/terraform-foundation-aws-stack/commit/396ca0bef0022f05498733ab368049d9b780373d))

## [9.2.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v9.1.1...v9.2.0) (2026-10-29)


### Features

* **cni-bootstrap:** use pelotech/terraform-helm-cni-bootstrap instead of the submodule ([#191](https://github.com/pelotech/terraform-foundation-aws-stack/issues/191)) ([870170d](https://github.com/pelotech/terraform-foundation-aws-stack/commit/870170d63a32cddc08342ee5e0d9c67ef5633492))


### Chores

* **deps:** bump flake-parts from `31729ca` to `024633c` ([#193](https://github.com/pelotech/terraform-foundation-aws-stack/issues/193)) ([1327a78](https://github.com/pelotech/terraform-foundation-aws-stack/commit/1327a781e4f8ef21aaab01eee049f1b70e3a19c7))
* **deps:** bump nixpkgs from `e554fab` to `55bfb4d` ([#200](https://github.com/pelotech/terraform-foundation-aws-stack/issues/200)) ([7b2b333](https://github.com/pelotech/terraform-foundation-aws-stack/commit/7b2b33336204803e3b6c32574de926fb5e172e29))
* **deps:** update actions/create-github-app-token digest to 64ab729 ([#195](https://github.com/pelotech/terraform-foundation-aws-stack/issues/195)) ([e881d3e](https://github.com/pelotech/terraform-foundation-aws-stack/commit/e881d3ecd357f66967ba974228b2a27f11f30c67))
* **deps:** update cachix/install-nix-action action to v31.11.3 ([#196](https://github.com/pelotech/terraform-foundation-aws-stack/issues/196)) ([487bbd8](https://github.com/pelotech/terraform-foundation-aws-stack/commit/487bbd86024f2fcfa8cfaf66d38fcac2887aabcb))
* **deps:** update ghcr.io/kubeovn/charts/kube-ovn-v2 docker tag to v1.16.15 ([#188](https://github.com/pelotech/terraform-foundation-aws-stack/issues/188)) ([2c88771](https://github.com/pelotech/terraform-foundation-aws-stack/commit/2c887717425a48948956403d1671ecc79f529170))
* **deps:** update oras-project/setup-oras action to v2.0.3 ([#203](https://github.com/pelotech/terraform-foundation-aws-stack/issues/203)) ([5ab5775](https://github.com/pelotech/terraform-foundation-aws-stack/commit/5ab5775505a674923468b2be1401a098f74d9dd0))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.109.3 ([#189](https://github.com/pelotech/terraform-foundation-aws-stack/issues/189)) ([5713dc3](https://github.com/pelotech/terraform-foundation-aws-stack/commit/5713dc361d840576249184c2fd794e36b282c454))
* **deps:** update pre-commit hook zizmorcore/zizmor-pre-commit to v1.31.1 ([#197](https://github.com/pelotech/terraform-foundation-aws-stack/issues/197)) ([71d6578](https://github.com/pelotech/terraform-foundation-aws-stack/commit/71d657834fc0c551c039747d081393baa3c3d8fe))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v5.17.0 ([#192](https://github.com/pelotech/terraform-foundation-aws-stack/issues/192)) ([35f0a5e](https://github.com/pelotech/terraform-foundation-aws-stack/commit/35f0a5ec4a45ddf3db258c373d8894bc985c589c))
* publish each release as an OpenTofu module package to ghcr.io (J6) ([#202](https://github.com/pelotech/terraform-foundation-aws-stack/issues/202)) ([e6d1bfe](https://github.com/pelotech/terraform-foundation-aws-stack/commit/e6d1bfe8d88626267af6d643d30f03409644bc27))

## [9.1.1](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v9.1.0...v9.1.1) (2026-09-23)


### Bug Fixes

* always set coredns addon configuration_values and prefer managed node groups ([#184](https://github.com/pelotech/terraform-foundation-aws-stack/issues/184)) ([54f7378](https://github.com/pelotech/terraform-foundation-aws-stack/commit/54f7378f51ec3894238d6d3b669ed97110a6cdb1))


### Chores

* **deps:** update ghcr.io/kubeovn/charts/kube-ovn-v2 docker tag to v1.16.6 ([#180](https://github.com/pelotech/terraform-foundation-aws-stack/issues/180)) ([e7deb3e](https://github.com/pelotech/terraform-foundation-aws-stack/commit/e7deb3ea2e54f5a174cca878c98bd7c38f3640ef))
* **deps:** update ghcr.io/kubeovn/charts/kube-ovn-v2 docker tag to v1.16.7 ([#185](https://github.com/pelotech/terraform-foundation-aws-stack/issues/185)) ([9f774ed](https://github.com/pelotech/terraform-foundation-aws-stack/commit/9f774ede683514f1454c49494b718ff07ea47465))
* **deps:** update helm release cilium to v1.20.2 ([#149](https://github.com/pelotech/terraform-foundation-aws-stack/issues/149)) ([2b47354](https://github.com/pelotech/terraform-foundation-aws-stack/commit/2b47354584c9d93e070cba35aebe12a7c4b907bc))
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.27.0 ([#182](https://github.com/pelotech/terraform-foundation-aws-stack/issues/182)) ([cd020fa](https://github.com/pelotech/terraform-foundation-aws-stack/commit/cd020fa147ddbc1faadd4ca25f6caca60b29dcc4))
* **deps:** update terraform terraform-aws-modules/eks/aws to v21.25.3 ([#186](https://github.com/pelotech/terraform-foundation-aws-stack/issues/186)) ([dd3f173](https://github.com/pelotech/terraform-foundation-aws-stack/commit/dd3f17345a880f796abdb2e66373457321f18e98))
* **kube-ovn-v2:** add resource defaults + ovs pod replacement ([#181](https://github.com/pelotech/terraform-foundation-aws-stack/issues/181)) ([a02b9b3](https://github.com/pelotech/terraform-foundation-aws-stack/commit/a02b9b31826e054463b15fae98fd270b6e519ded))

## [9.1.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v9.0.1...v9.1.0) (2026-09-18)


### Features

* add nix dev shell with direnv, prek and tenv ([#177](https://github.com/pelotech/terraform-foundation-aws-stack/issues/177)) ([5f9daa3](https://github.com/pelotech/terraform-foundation-aws-stack/commit/5f9daa3f99aaee9c8ef177d285d0a5b0ef09ee9f))
* **kube-ovn-cni:** kube-ovn-controller node-pinning ([#166](https://github.com/pelotech/terraform-foundation-aws-stack/issues/166)) ([5689d1b](https://github.com/pelotech/terraform-foundation-aws-stack/commit/5689d1b2dbee0ecb603732d734ac491db932e212))


### Bug Fixes

* restore upstream fck-nat module at v1.6.1 ([#178](https://github.com/pelotech/terraform-foundation-aws-stack/issues/178)) ([8c37600](https://github.com/pelotech/terraform-foundation-aws-stack/commit/8c3760075b42a3c964377fca7145af243c7d513e))


### Chores

* **deps:** update dependency aquasecurity/trivy to v0.74.0 ([#167](https://github.com/pelotech/terraform-foundation-aws-stack/issues/167)) ([0d0e398](https://github.com/pelotech/terraform-foundation-aws-stack/commit/0d0e398145560fb02f6809ca541a06634f2ca163))
* **deps:** update dependency terraform-linters/tflint to v0.64.0 ([#160](https://github.com/pelotech/terraform-foundation-aws-stack/issues/160)) ([bcf5e79](https://github.com/pelotech/terraform-foundation-aws-stack/commit/bcf5e79d501147c065ed884d41896411c22f96c4))
* **deps:** update ghcr.io/kubeovn/charts/kube-ovn-v2 docker tag to v1.16.5 ([#179](https://github.com/pelotech/terraform-foundation-aws-stack/issues/179)) ([93aee57](https://github.com/pelotech/terraform-foundation-aws-stack/commit/93aee579db2585df3e18afdbeeedd6381b2668ed))
* **deps:** update pre-commit hook adrienverge/yamllint to v1.38.0 ([#161](https://github.com/pelotech/terraform-foundation-aws-stack/issues/161)) ([a78b018](https://github.com/pelotech/terraform-foundation-aws-stack/commit/a78b01865c2bb4741fa436936edf76c5f8624c08))
* **deps:** update pre-commit hook alessandrojcm/commitlint-pre-commit-hook to v9.26.0 ([#163](https://github.com/pelotech/terraform-foundation-aws-stack/issues/163)) ([830fa82](https://github.com/pelotech/terraform-foundation-aws-stack/commit/830fa8299a85ad622ea684a2f2163c75216338cb))
* **deps:** update pre-commit hook antonbabenko/pre-commit-terraform to v1.109.1 ([#164](https://github.com/pelotech/terraform-foundation-aws-stack/issues/164)) ([ea698bf](https://github.com/pelotech/terraform-foundation-aws-stack/commit/ea698bfe42f1705d7603bfd80b51fe00e923efe2))
* **deps:** update pre-commit hook pre-commit/pre-commit-hooks to v6 ([#165](https://github.com/pelotech/terraform-foundation-aws-stack/issues/165)) ([8b770af](https://github.com/pelotech/terraform-foundation-aws-stack/commit/8b770afe1e1912107387a962381003db837e6fc0))
* **deps:** update terraform terraform-aws-modules/iam/aws to v6.8.1 ([#170](https://github.com/pelotech/terraform-foundation-aws-stack/issues/170)) ([3bffaea](https://github.com/pelotech/terraform-foundation-aws-stack/commit/3bffaea42e007c0e879c5e00a4ffa90e4dbc8f3c))
* **deps:** update terraform terraform-aws-modules/iam/aws to v6.8.2 ([#174](https://github.com/pelotech/terraform-foundation-aws-stack/issues/174)) ([1033aa0](https://github.com/pelotech/terraform-foundation-aws-stack/commit/1033aa08b4531f84b1b68ce3f45a2f2b4fe105b4))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v5.16.0 ([#172](https://github.com/pelotech/terraform-foundation-aws-stack/issues/172)) ([de09ddf](https://github.com/pelotech/terraform-foundation-aws-stack/commit/de09ddfc3c6d172087dead6711e8d91367753591))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v5.16.1 ([#175](https://github.com/pelotech/terraform-foundation-aws-stack/issues/175)) ([b7f1b2a](https://github.com/pelotech/terraform-foundation-aws-stack/commit/b7f1b2a983f2925c2fedee3ceca34a023a0a1dcc))
* **deps:** update terraform terraform-aws-modules/vpc/aws to v6.7.3 ([#169](https://github.com/pelotech/terraform-foundation-aws-stack/issues/169)) ([6fe1889](https://github.com/pelotech/terraform-foundation-aws-stack/commit/6fe1889d611dab6ca5956c74f40f46be4915105c))
* **deps:** update terraform-aws-modules/eks ([#168](https://github.com/pelotech/terraform-foundation-aws-stack/issues/168)) ([9bad19e](https://github.com/pelotech/terraform-foundation-aws-stack/commit/9bad19ece8b9715f70d008ff3b4101df59a5635d))
* **deps:** update terraform-linters/setup-tflint action to v6.3.1 ([#171](https://github.com/pelotech/terraform-foundation-aws-stack/issues/171)) ([8fae7b5](https://github.com/pelotech/terraform-foundation-aws-stack/commit/8fae7b5212190ee4e3cd8047cb0161d3885342e3))

## [9.0.1](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v9.0.0...v9.0.1) (2026-08-07)


### Bug Fixes

* add the ability to set the release_name for the custom chart ([2a5b19f](https://github.com/pelotech/terraform-foundation-aws-stack/commit/2a5b19f1d8c8812fde8d09e667a96060894b83c2))


### Chores

* cancel in progress pre-commit for PRs ([8faa801](https://github.com/pelotech/terraform-foundation-aws-stack/commit/8faa801781be39a0cf9bc3e19ffd4bbf9729b0d5))

## [9.0.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v8.1.1...v9.0.0) (2026-08-07)


### ⚠ BREAKING CHANGES

* EKS Pod Identity by default, with per-identity IRSA fallback ([#152](https://github.com/pelotech/terraform-foundation-aws-stack/issues/152))

### Features

* EKS Pod Identity by default, with per-identity IRSA fallback ([#152](https://github.com/pelotech/terraform-foundation-aws-stack/issues/152)) ([469c57d](https://github.com/pelotech/terraform-foundation-aws-stack/commit/469c57d896dfdacc53291e87966c0381fde2302a))


### Chores

* **deps:** update dependency aquasecurity/trivy to v0.73.0 ([#153](https://github.com/pelotech/terraform-foundation-aws-stack/issues/153)) ([947371b](https://github.com/pelotech/terraform-foundation-aws-stack/commit/947371b22573557fecd1b2039638edcfc07343c1))
* **deps:** update dependency minamijoyo/hcledit to v0.2.18 ([#156](https://github.com/pelotech/terraform-foundation-aws-stack/issues/156)) ([d924b8b](https://github.com/pelotech/terraform-foundation-aws-stack/commit/d924b8b217a84716316664b070b3c69532672829))
* **deps:** update dependency terraform-docs/terraform-docs to v0.24.0 ([#158](https://github.com/pelotech/terraform-foundation-aws-stack/issues/158)) ([ea6e0c0](https://github.com/pelotech/terraform-foundation-aws-stack/commit/ea6e0c0e3706c3ba6afd7a05ba260ae8be5d58d9))
* **deps:** update terraform terraform-aws-modules/eks/aws to v21.24.2 ([#154](https://github.com/pelotech/terraform-foundation-aws-stack/issues/154)) ([fd75fe3](https://github.com/pelotech/terraform-foundation-aws-stack/commit/fd75fe334155878a7ae0c1362b3017afc20e43ad))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v5.15.4 ([#155](https://github.com/pelotech/terraform-foundation-aws-stack/issues/155)) ([78f2736](https://github.com/pelotech/terraform-foundation-aws-stack/commit/78f2736e52efb38386f20810e5702a33a57825ce))

## [8.1.1](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v8.1.0...v8.1.1) (2026-08-01)


### Chores

* **deps:** update terraform terraform-aws-modules/eks/aws to v21.24.1 ([#150](https://github.com/pelotech/terraform-foundation-aws-stack/issues/150)) ([84cb713](https://github.com/pelotech/terraform-foundation-aws-stack/commit/84cb7136aa74bb56ba60c923170e2a3543fe594b))
* **deps:** update terraform terraform-aws-modules/iam/aws to v6.8.0 ([#148](https://github.com/pelotech/terraform-foundation-aws-stack/issues/148)) ([74e1e78](https://github.com/pelotech/terraform-foundation-aws-stack/commit/74e1e78568bdb8c8632a940d343e276b3dd83181))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v5.15.3 ([#147](https://github.com/pelotech/terraform-foundation-aws-stack/issues/147)) ([c6a76d7](https://github.com/pelotech/terraform-foundation-aws-stack/commit/c6a76d7aa01c491797d91c44999de43355a3a024))
* **dep:** use fork till PR gets released ([2798724](https://github.com/pelotech/terraform-foundation-aws-stack/commit/2798724706ba1bd4fc5350c01cc3d4867850bc99))

## [8.1.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v8.0.0...v8.1.0) (2026-07-23)


### Features

* add auto_rollout config and document switching eip from nat gateway to nat instance ([#146](https://github.com/pelotech/terraform-foundation-aws-stack/issues/146)) ([4aa5419](https://github.com/pelotech/terraform-foundation-aws-stack/commit/4aa5419c4a367db7cd9487e5f01b4da840d48765))
* expose initial node group force_update_version ([#144](https://github.com/pelotech/terraform-foundation-aws-stack/issues/144)) ([faddcb6](https://github.com/pelotech/terraform-foundation-aws-stack/commit/faddcb6c125db909f7eb2253f09e795cce280be5))


### Chores

* **deps:** update helm release cilium to v1.19.6 ([#141](https://github.com/pelotech/terraform-foundation-aws-stack/issues/141)) ([b3c6c05](https://github.com/pelotech/terraform-foundation-aws-stack/commit/b3c6c056597dba988a53235bc63d2174fbdf14b4))

## [8.0.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v7.1.1...v8.0.0) (2026-07-21)


### ⚠ BREAKING CHANGES

* stack_cni selector + declarative CNI bootstrap (cni-bootstrap module)    ([#138](https://github.com/pelotech/terraform-foundation-aws-stack/issues/138))

### Features

* stack_cni selector + declarative CNI bootstrap (cni-bootstrap module)    ([#138](https://github.com/pelotech/terraform-foundation-aws-stack/issues/138)) ([5df80a6](https://github.com/pelotech/terraform-foundation-aws-stack/commit/5df80a65aad6a5f3504c3b24f5e6ffe3cf45a004))


### Chores

* **config:** migrate Renovate config ([#142](https://github.com/pelotech/terraform-foundation-aws-stack/issues/142)) ([c2be191](https://github.com/pelotech/terraform-foundation-aws-stack/commit/c2be191cedcc2145286cdbcd728f313123ad71d9))
* **deps:** update actions/checkout digest to 3d3c42e ([#140](https://github.com/pelotech/terraform-foundation-aws-stack/issues/140)) ([d1909d4](https://github.com/pelotech/terraform-foundation-aws-stack/commit/d1909d4d9101239e52e8f2b465bb9f4bd8bc978c))
* **deps:** update dependency aquasecurity/trivy to v0.72.0 ([#137](https://github.com/pelotech/terraform-foundation-aws-stack/issues/137)) ([77c374e](https://github.com/pelotech/terraform-foundation-aws-stack/commit/77c374e39dc1d48c1fd8b21aa7c6e233ad834a85))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v5.14.1 ([#133](https://github.com/pelotech/terraform-foundation-aws-stack/issues/133)) ([3c1a87f](https://github.com/pelotech/terraform-foundation-aws-stack/commit/3c1a87f7f6f4e4fc532c221a1fdd64d5c6edbabf))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v5.15.1 ([#139](https://github.com/pelotech/terraform-foundation-aws-stack/issues/139)) ([af7c8fb](https://github.com/pelotech/terraform-foundation-aws-stack/commit/af7c8fba4aa19c1ccaa2c19929ad2f5593734d61))
* **deps:** update terraform-aws-modules/eks ([#134](https://github.com/pelotech/terraform-foundation-aws-stack/issues/134)) ([ce31857](https://github.com/pelotech/terraform-foundation-aws-stack/commit/ce318576b8918f4be2b85a5ade108fea309d0a7c))
* **deps:** update tflint plugin terraform-linters/tflint-ruleset-aws to v0.48.0 ([#136](https://github.com/pelotech/terraform-foundation-aws-stack/issues/136)) ([7b709ad](https://github.com/pelotech/terraform-foundation-aws-stack/commit/7b709ad5610f3b97c8fea44f3c0c35dc2583ed09))


### Docs

* **cni-bootstrap:** document adopting an existing helm release via terraform import ([#143](https://github.com/pelotech/terraform-foundation-aws-stack/issues/143)) ([bb8600f](https://github.com/pelotech/terraform-foundation-aws-stack/commit/bb8600fed788ad9e81b7340ee4d07f1e00a2c872))

## [7.1.1](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v7.1.0...v7.1.1) (2026-06-20)


### Chores

* add write back for updates to readme from renovate PRs or general changes ([71e828d](https://github.com/pelotech/terraform-foundation-aws-stack/commit/71e828dd122284ce96a406cfea354bf02db1383d))
* **config:** migrate Renovate config ([#131](https://github.com/pelotech/terraform-foundation-aws-stack/issues/131)) ([f9dd9c2](https://github.com/pelotech/terraform-foundation-aws-stack/commit/f9dd9c2cbca8eecfdcd82c28958af8514c561b84))
* **deps:** update actions/checkout action to v7 ([#129](https://github.com/pelotech/terraform-foundation-aws-stack/issues/129)) ([2c857f1](https://github.com/pelotech/terraform-foundation-aws-stack/commit/2c857f1effcdb051046d41391ee30d9d2d50710a))
* **deps:** update aquasecurity/setup-trivy action to v0.3.1 ([#127](https://github.com/pelotech/terraform-foundation-aws-stack/issues/127)) ([ff81911](https://github.com/pelotech/terraform-foundation-aws-stack/commit/ff819111d92b6a7a9107e99414c67a2ac344e7d2))
* **deps:** update dependency aquasecurity/trivy to v0.71.2 ([#126](https://github.com/pelotech/terraform-foundation-aws-stack/issues/126)) ([52ce14f](https://github.com/pelotech/terraform-foundation-aws-stack/commit/52ce14f2c931b88592fc228f439e996d844a9594))
* **deps:** update hashicorp/setup-terraform action to v4.0.1 ([#132](https://github.com/pelotech/terraform-foundation-aws-stack/issues/132)) ([bd0eb9c](https://github.com/pelotech/terraform-foundation-aws-stack/commit/bd0eb9c37a4890db0614dafa7f0510a0331a7748))
* **deps:** update min terraform/tofu version to 1.9.0 ([6aa8e0b](https://github.com/pelotech/terraform-foundation-aws-stack/commit/6aa8e0b60fe70086d7bc026530ba1cbc3e9f6148))
* **deps:** update terraform rajiska/fck-nat/aws to v1.6.0 ([#122](https://github.com/pelotech/terraform-foundation-aws-stack/issues/122)) ([2947a0d](https://github.com/pelotech/terraform-foundation-aws-stack/commit/2947a0de98a2993069a06b7b95d3495e703a40d4))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v5.14.0 ([#119](https://github.com/pelotech/terraform-foundation-aws-stack/issues/119)) ([27f5483](https://github.com/pelotech/terraform-foundation-aws-stack/commit/27f548388292b248d14fcc5a10f83e2136e43fc6))
* **deps:** update terraform-aws-modules/eks to v21.23.0 ([#120](https://github.com/pelotech/terraform-foundation-aws-stack/issues/120)) ([645ce84](https://github.com/pelotech/terraform-foundation-aws-stack/commit/645ce844ef7ed9adc8ead8286d82beb24dd1e1a7))
* **deps:** update terraform-aws-modules/iam to v6.6.1 ([#125](https://github.com/pelotech/terraform-foundation-aws-stack/issues/125)) ([f9f11e3](https://github.com/pelotech/terraform-foundation-aws-stack/commit/f9f11e34aa4fc35eb76707174f02da0327217b00))
* fix for commit back with renovate and don't re-run workflow ([14054ca](https://github.com/pelotech/terraform-foundation-aws-stack/commit/14054cacffb8b162224f7ad3db85157bf4ddb29b))
* switch renovate to best-practices ([3752496](https://github.com/pelotech/terraform-foundation-aws-stack/commit/37524965511da726dd8a2fd27823c717a9f5c457))
* switch to use release-please github app for release please and doc commit back to keep the actiosn running ([5655bdf](https://github.com/pelotech/terraform-foundation-aws-stack/commit/5655bdf38f468c3e5690fb29085940c501011374))
* update to TF 1.9 ([5c507b7](https://github.com/pelotech/terraform-foundation-aws-stack/commit/5c507b772e0d9eecc6e65f3d83dd59698ec3ac5a))
* update to use release-please email ([120354a](https://github.com/pelotech/terraform-foundation-aws-stack/commit/120354a66f3adcc62e4101e141f185aea4315d68))


### Docs

* disable docs tie to lockfile ([3aaafe4](https://github.com/pelotech/terraform-foundation-aws-stack/commit/3aaafe4d7f21a0a3c4521b22dce578beed78803d))
* update ([90184c4](https://github.com/pelotech/terraform-foundation-aws-stack/commit/90184c40532a6611c776a33fce9f8477c5db4ea5))

## [7.1.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v7.0.0...v7.1.0) (2026-05-27)


### Features

* add node IAM additional policies variable ([#98](https://github.com/pelotech/terraform-foundation-aws-stack/issues/98)) ([5bf5093](https://github.com/pelotech/terraform-foundation-aws-stack/commit/5bf5093bede1ccadf35724b41df85e3aca2e5cf2))
* add pre-bootstrap user data for EKS nodes ([#97](https://github.com/pelotech/terraform-foundation-aws-stack/issues/97)) ([affd694](https://github.com/pelotech/terraform-foundation-aws-stack/commit/affd694280bb66ce6c5ab936e3b89d1bf7c5b106))


### Bug Fixes

* add missing var `node_iam_additional_policies` ([#124](https://github.com/pelotech/terraform-foundation-aws-stack/issues/124)) ([f23f652](https://github.com/pelotech/terraform-foundation-aws-stack/commit/f23f65244c1c925f890139efe374a6c3fd4af0bd))

## [7.0.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v6.0.1...v7.0.0) (2026-04-30)


### ⚠ BREAKING CHANGES

* make vpc-cni opt-in and add explicit addon management ([#116](https://github.com/pelotech/terraform-foundation-aws-stack/issues/116))

### Features

* make vpc-cni opt-in and add explicit addon management ([#116](https://github.com/pelotech/terraform-foundation-aws-stack/issues/116)) ([d84cd31](https://github.com/pelotech/terraform-foundation-aws-stack/commit/d84cd31387db4dabc8cb315f0ad5a2f81d813ef2))


### Chores

* **deps:** update terraform terraform-aws-modules/eks/aws to v21.19.0 ([#115](https://github.com/pelotech/terraform-foundation-aws-stack/issues/115)) ([5e1a517](https://github.com/pelotech/terraform-foundation-aws-stack/commit/5e1a517d414691ae849ec5b733ae52a7f6f64706))
* **deps:** update terraform terraform-aws-modules/iam/aws to v6.6.0 ([#117](https://github.com/pelotech/terraform-foundation-aws-stack/issues/117)) ([4f0517c](https://github.com/pelotech/terraform-foundation-aws-stack/commit/4f0517c034a75334fe853889d2c11e88bc2c0309))

## [6.0.1](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v6.0.0...v6.0.1) (2026-04-25)


### Chores

* add trivy scan to the project ([af120a5](https://github.com/pelotech/terraform-foundation-aws-stack/commit/af120a55857b714a2ee0692a4a89c24ec0ac83eb))
* **deps:** update googleapis/release-please-action action to v5 ([#111](https://github.com/pelotech/terraform-foundation-aws-stack/issues/111)) ([addeed0](https://github.com/pelotech/terraform-foundation-aws-stack/commit/addeed073e3687b0a9d2e7249847fa046df76f6f))
* **deps:** update googleapis/release-please-action digest to 5c625bf ([#109](https://github.com/pelotech/terraform-foundation-aws-stack/issues/109)) ([12fe386](https://github.com/pelotech/terraform-foundation-aws-stack/commit/12fe38638e28557f1202f0e1ace593457051719c))
* **deps:** update terraform terraform-aws-modules/eks/aws to v21.17.1 ([#106](https://github.com/pelotech/terraform-foundation-aws-stack/issues/106)) ([5ec7240](https://github.com/pelotech/terraform-foundation-aws-stack/commit/5ec72404b1d5f7550344e0ce4e3927a818743022))
* **deps:** update terraform terraform-aws-modules/eks/aws to v21.18.0 ([#110](https://github.com/pelotech/terraform-foundation-aws-stack/issues/110)) ([dcce710](https://github.com/pelotech/terraform-foundation-aws-stack/commit/dcce7103ad8295fbc18b40188baba0ce72336a41))
* **deps:** update terraform terraform-aws-modules/iam/aws to v6.5.0 ([#112](https://github.com/pelotech/terraform-foundation-aws-stack/issues/112)) ([024a5c1](https://github.com/pelotech/terraform-foundation-aws-stack/commit/024a5c1aadd5254f4b4cc07d237f5938ef29d0ca))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v5.12.0 ([#105](https://github.com/pelotech/terraform-foundation-aws-stack/issues/105)) ([6dcc5e6](https://github.com/pelotech/terraform-foundation-aws-stack/commit/6dcc5e6e376f474714b96039a208de930f092fce))
* **deps:** update terraform terraform-aws-modules/vpc/aws to v6.6.1 ([#107](https://github.com/pelotech/terraform-foundation-aws-stack/issues/107)) ([f2f695f](https://github.com/pelotech/terraform-foundation-aws-stack/commit/f2f695f85060326be91c0758d1c50d0380fc8706))
* **deps:** update tflint plugin terraform-linters/tflint-ruleset-aws to v0.47.0 ([#104](https://github.com/pelotech/terraform-foundation-aws-stack/issues/104)) ([2980f30](https://github.com/pelotech/terraform-foundation-aws-stack/commit/2980f30860c069e2e1cbc4cc3b0e73d051228f24))
* harden module tooling and input validation ([b311b97](https://github.com/pelotech/terraform-foundation-aws-stack/commit/b311b97d6357899b6937b548db70b6d398b6b7b2))
* update concurrency and dep updates ([6eb17a9](https://github.com/pelotech/terraform-foundation-aws-stack/commit/6eb17a99a63b23589886d95be590e469140f829c))
* use latest terraform-docs version ([ba3c345](https://github.com/pelotech/terraform-foundation-aws-stack/commit/ba3c3459e323a61fe0f4cf19c40ec0863977d904))
* use temp dir to install tools ([6914cd9](https://github.com/pelotech/terraform-foundation-aws-stack/commit/6914cd937bf438312a7a7e0317b10f1fa8e843d8))

## [6.0.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v5.2.2...v6.0.0) (2026-03-05)


### ⚠ BREAKING CHANGES

* remove deprecated variable

### Features

* add configurable EKS control plane logging ([#96](https://github.com/pelotech/terraform-foundation-aws-stack/issues/96)) ([b8cdfe6](https://github.com/pelotech/terraform-foundation-aws-stack/commit/b8cdfe6d4f67a931da493c397ecc5dd5628a80fd))
* add permissions boundary support for all IAM roles ([#95](https://github.com/pelotech/terraform-foundation-aws-stack/issues/95)) ([8abfeeb](https://github.com/pelotech/terraform-foundation-aws-stack/commit/8abfeeb4f5f85b154bc4345af8f857acb6ee4320))
* add toggle for EKS cluster endpoint public access ([#103](https://github.com/pelotech/terraform-foundation-aws-stack/issues/103)) ([f81418a](https://github.com/pelotech/terraform-foundation-aws-stack/commit/f81418aaa9bb82c7056e882576be658be4bc706c))
* add toggle for node security group creation ([#102](https://github.com/pelotech/terraform-foundation-aws-stack/issues/102)) ([9975721](https://github.com/pelotech/terraform-foundation-aws-stack/commit/9975721bc5f81ce6eee759fcc1a5bb1ebd5f02dc))
* allow pre-creation of EIPs for adding to ip authorized list ([2068088](https://github.com/pelotech/terraform-foundation-aws-stack/commit/2068088d2f1d35ab554c3ec53d4879437ea864b7))
* expose additional module outputs ([#101](https://github.com/pelotech/terraform-foundation-aws-stack/issues/101)) ([02353e1](https://github.com/pelotech/terraform-foundation-aws-stack/commit/02353e16e1bf65de4dc738296cd89e12db4107bc))


### Refactors

* remove deprecated variable ([1ba2f7c](https://github.com/pelotech/terraform-foundation-aws-stack/commit/1ba2f7c06287800224219c1394063fcdc45c9473))


### Chores

* document partition-awareness in data source ([#100](https://github.com/pelotech/terraform-foundation-aws-stack/issues/100)) ([1576a3b](https://github.com/pelotech/terraform-foundation-aws-stack/commit/1576a3bfd66974a9d5f20812baa10f268d062a09))

## [5.2.2](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v5.2.1...v5.2.2) (2026-02-26)


### Bug Fixes

* new variable used in all location for enabling nat instance ([7a1836e](https://github.com/pelotech/terraform-foundation-aws-stack/commit/7a1836e74b849ae2db2145266ff5775ccd40a1cf))

## [5.2.1](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v5.2.0...v5.2.1) (2026-02-26)


### Refactors

* rename variables to more friendly versions and default to t4g.micro vs t3.micro for pricing/perf ([#90](https://github.com/pelotech/terraform-foundation-aws-stack/issues/90)) ([3a01deb](https://github.com/pelotech/terraform-foundation-aws-stack/commit/3a01deb423517f87222f201f0be2cd7a4caf1b1f))


### Chores

* **deps:** update hashicorp/setup-terraform action to v4 ([#92](https://github.com/pelotech/terraform-foundation-aws-stack/issues/92)) ([05f86a1](https://github.com/pelotech/terraform-foundation-aws-stack/commit/05f86a174bf7de73bea6ffd5074f69cad069d7a0))
* fmt, typo, group renovate ([e079403](https://github.com/pelotech/terraform-foundation-aws-stack/commit/e079403b673705841744baccb83605393ecc60fa))

## [5.2.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v5.1.0...v5.2.0) (2026-02-14)


### Features

* add eip to fck-nat and make ami choice configurable ([#88](https://github.com/pelotech/terraform-foundation-aws-stack/issues/88)) ([38e742e](https://github.com/pelotech/terraform-foundation-aws-stack/commit/38e742e0fca49545a32107503adf6f552c5a6a9c))

## [5.1.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v5.0.6...v5.1.0) (2026-02-05)


### Features

* upgrade to eks 1.35 ([#86](https://github.com/pelotech/terraform-foundation-aws-stack/issues/86)) ([82b69a7](https://github.com/pelotech/terraform-foundation-aws-stack/commit/82b69a7d45e1687f825b86bcd4114b1b6790b938))


### Chores

* **deps:** update actions/checkout digest to de0fac2 ([#85](https://github.com/pelotech/terraform-foundation-aws-stack/issues/85)) ([57dd537](https://github.com/pelotech/terraform-foundation-aws-stack/commit/57dd537dc1ed0155dc664a7d2b7ee61c6bb56a43))
* **deps:** update terraform terraform-aws-modules/eks/aws to v21.15.1 ([#83](https://github.com/pelotech/terraform-foundation-aws-stack/issues/83)) ([f2d113f](https://github.com/pelotech/terraform-foundation-aws-stack/commit/f2d113f70e1c311f919e0148de8eea9bdffa4a1d))
* **deps:** update terraform terraform-aws-modules/iam/aws to v6.4.0 ([#84](https://github.com/pelotech/terraform-foundation-aws-stack/issues/84)) ([2de189e](https://github.com/pelotech/terraform-foundation-aws-stack/commit/2de189ea15ec9d14021055cbfe693ef71ed475eb))

## [5.0.6](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v5.0.5...v5.0.6) (2026-01-18)


### Refactors

* update for latest iam modules - requires recreation of the policy due to new name format ([#81](https://github.com/pelotech/terraform-foundation-aws-stack/issues/81)) ([2d07f1c](https://github.com/pelotech/terraform-foundation-aws-stack/commit/2d07f1c7d29255b2c600574038ff59e106d0c965))

## [5.0.5](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v5.0.4...v5.0.5) (2026-01-18)


### Chores

* add renovate github pinning ([413c9d5](https://github.com/pelotech/terraform-foundation-aws-stack/commit/413c9d5d50a1fd6436d298b1c4b6f570f63cf788))
* **deps:** pin dependencies ([#80](https://github.com/pelotech/terraform-foundation-aws-stack/issues/80)) ([0b7de16](https://github.com/pelotech/terraform-foundation-aws-stack/commit/0b7de160b8c8965b725bb7317848d3bdb134d73f))
* **deps:** update actions/checkout action to v6 ([#77](https://github.com/pelotech/terraform-foundation-aws-stack/issues/77)) ([79a8f88](https://github.com/pelotech/terraform-foundation-aws-stack/commit/79a8f88abd12b8c4b69f92f17ef0dd28c5d23335))
* **deps:** update terraform terraform-aws-modules/eks/aws to v21.14.0 ([#75](https://github.com/pelotech/terraform-foundation-aws-stack/issues/75)) ([2815af8](https://github.com/pelotech/terraform-foundation-aws-stack/commit/2815af8f24fce4ff04ad195545bb3a870407a9ca))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v5.10.0 ([#78](https://github.com/pelotech/terraform-foundation-aws-stack/issues/78)) ([fb5cde8](https://github.com/pelotech/terraform-foundation-aws-stack/commit/fb5cde8cc51b005abd30b180045464548d3223f8))
* **deps:** update terraform terraform-aws-modules/vpc/aws to v6.6.0 ([#76](https://github.com/pelotech/terraform-foundation-aws-stack/issues/76)) ([d89342c](https://github.com/pelotech/terraform-foundation-aws-stack/commit/d89342c4a800a4ffa9f66c9382bd2ca8e673e305))
* **deps:** update tflint plugin terraform-linters/tflint-ruleset-aws to v0.44.0 ([#73](https://github.com/pelotech/terraform-foundation-aws-stack/issues/73)) ([67da665](https://github.com/pelotech/terraform-foundation-aws-stack/commit/67da66570d0730c4cd6cdb802b0ecdcf45efcafc))
* **deps:** update tflint plugin terraform-linters/tflint-ruleset-aws to v0.45.0 ([#79](https://github.com/pelotech/terraform-foundation-aws-stack/issues/79)) ([71f471c](https://github.com/pelotech/terraform-foundation-aws-stack/commit/71f471ce63d1f9dee17c9faf395ca285d8406085))

## [5.0.4](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v5.0.3...v5.0.4) (2025-10-27)


### Chores

* **deps:** update terraform terraform-aws-modules/eks/aws to v21.8.0 ([#71](https://github.com/pelotech/terraform-foundation-aws-stack/issues/71)) ([96526d1](https://github.com/pelotech/terraform-foundation-aws-stack/commit/96526d18d6135c619be468986e8cfcff278b8973))
* use inline policy to get around character limit ([f4df3de](https://github.com/pelotech/terraform-foundation-aws-stack/commit/f4df3deba2c78895d370423101eb719f6fce2083))

## [5.0.3](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v5.0.2...v5.0.3) (2025-10-22)


### Chores

* **deps:** update terraform terraform-aws-modules/eks/aws to v21.6.1 ([#67](https://github.com/pelotech/terraform-foundation-aws-stack/issues/67)) ([905b10b](https://github.com/pelotech/terraform-foundation-aws-stack/commit/905b10ba149f7065c773d1fa4a25d5a6bfafd3ea))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v5.8.2 ([#68](https://github.com/pelotech/terraform-foundation-aws-stack/issues/68)) ([71dca9f](https://github.com/pelotech/terraform-foundation-aws-stack/commit/71dca9f840f8cc634fa14a13f3f7e58e36965f0c))
* **deps:** update terraform terraform-aws-modules/vpc/aws to v6.5.0 ([#69](https://github.com/pelotech/terraform-foundation-aws-stack/issues/69)) ([75c5601](https://github.com/pelotech/terraform-foundation-aws-stack/commit/75c56010211ac4affb6d98e00375b0149ea40266))

## [5.0.2](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v5.0.1...v5.0.2) (2025-10-06)


### Bug Fixes

* upgrade to latest eks module, use forked karpenter module to reduce policy size ([85381cc](https://github.com/pelotech/terraform-foundation-aws-stack/commit/85381ccaa78f631ceb9d00531edf5525c418583f))


### Chores

* **deps:** update terraform terraform-aws-modules/vpc/aws to v6.4.0 ([#57](https://github.com/pelotech/terraform-foundation-aws-stack/issues/57)) ([bddf867](https://github.com/pelotech/terraform-foundation-aws-stack/commit/bddf867f899b67a79be0c0e6cea218cdab2b6dca))
* pre-commit fix ([8d91ff2](https://github.com/pelotech/terraform-foundation-aws-stack/commit/8d91ff287f03dbba09a89f4e17b3dcf8e668c1d8))

## [5.0.1](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v5.0.0...v5.0.1) (2025-09-27)


### Bug Fixes

* remove malformed resource and add option for hack to upgrade ([#62](https://github.com/pelotech/terraform-foundation-aws-stack/issues/62)) ([1294710](https://github.com/pelotech/terraform-foundation-aws-stack/commit/1294710722b1430d6df0605debada05c645f6ee9))


### Chores

* upgrade vpc, fck_nat, and s3 bucket modules ([#64](https://github.com/pelotech/terraform-foundation-aws-stack/issues/64)) ([1f9d387](https://github.com/pelotech/terraform-foundation-aws-stack/commit/1f9d387f4219fde16c2793462a408e7d4a134c5b))

## [5.0.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v4.0.2...v5.0.0) (2025-09-27)


### ⚠ BREAKING CHANGES

* upgrade eks module - has breaking change the to the interface ([#61](https://github.com/pelotech/terraform-foundation-aws-stack/issues/61))

### Features

* upgrade eks module - has breaking change the to the interface ([#61](https://github.com/pelotech/terraform-foundation-aws-stack/issues/61)) ([9aa7970](https://github.com/pelotech/terraform-foundation-aws-stack/commit/9aa7970ccda5cbd47d4d385eb6cc9a4c4f3fb15c))


### Chores

* **deps:** update tflint plugin terraform-linters/tflint-ruleset-aws to v0.43.0 ([#58](https://github.com/pelotech/terraform-foundation-aws-stack/issues/58)) ([d7ad2d3](https://github.com/pelotech/terraform-foundation-aws-stack/commit/d7ad2d31968caeda9d67b7c238aa34c0aec05d1c))

## [4.0.2](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v4.0.1...v4.0.2) (2025-09-06)


### Bug Fixes

* allow for created vpc to be output ([4c49fc9](https://github.com/pelotech/terraform-foundation-aws-stack/commit/4c49fc9c71ff10bde579428f59b4f24af0edcf70))
* **deps:** update actions/checkout action to v5 ([#53](https://github.com/pelotech/terraform-foundation-aws-stack/issues/53)) ([8f5f860](https://github.com/pelotech/terraform-foundation-aws-stack/commit/8f5f8609e9e7bc8049119317594eb8ce65d46a6c))
* **deps:** update terraform terraform-aws-modules/iam/aws to v5.60.0 ([#51](https://github.com/pelotech/terraform-foundation-aws-stack/issues/51)) ([e399954](https://github.com/pelotech/terraform-foundation-aws-stack/commit/e399954dbd15742997023237abfabcf613684481))
* **deps:** update tflint plugin terraform-linters/tflint-ruleset-aws to v0.42.0 ([#50](https://github.com/pelotech/terraform-foundation-aws-stack/issues/50)) ([89538e6](https://github.com/pelotech/terraform-foundation-aws-stack/commit/89538e658c6c400da97c3270482a5de9e5228417))


### Chores

* update release please to include more change log sections ([96422f9](https://github.com/pelotech/terraform-foundation-aws-stack/commit/96422f9730fbf4f273486383ae5d6a54403969b1))

## [4.0.1](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v4.0.0...v4.0.1) (2025-07-17)


### Bug Fixes

* fix typo in variable validation namespace instead of namespaces ([#47](https://github.com/pelotech/terraform-foundation-aws-stack/issues/47)) ([bf0a156](https://github.com/pelotech/terraform-foundation-aws-stack/commit/bf0a156f92265ec9583e291b74411f9e4dddcdcb))

## [4.0.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v3.0.0...v4.0.0) (2025-07-17)


### ⚠ BREAKING CHANGES

* make extra entries more flexible and remove redundant ci arns for the entries ([#45](https://github.com/pelotech/terraform-foundation-aws-stack/issues/45))

### Features

* make extra entries more flexible and remove redundant ci arns for the entries ([#45](https://github.com/pelotech/terraform-foundation-aws-stack/issues/45)) ([decaf67](https://github.com/pelotech/terraform-foundation-aws-stack/commit/decaf679a4426906302a3abbbf5bcc4a260adf99))


### Bug Fixes

* **deps:** update terraform terraform-aws-modules/eks/aws to v20.37.2 ([#44](https://github.com/pelotech/terraform-foundation-aws-stack/issues/44)) ([c113b70](https://github.com/pelotech/terraform-foundation-aws-stack/commit/c113b705195a7b2aa272c29e7d50f643946fefb9))
* **deps:** update terraform terraform-aws-modules/iam/aws to v5.59.0 ([#43](https://github.com/pelotech/terraform-foundation-aws-stack/issues/43)) ([54cb519](https://github.com/pelotech/terraform-foundation-aws-stack/commit/54cb519c9757e5f9bb813de6926cef9b500f3a1e))

## [3.0.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v2.0.0...v3.0.0) (2025-06-28)


### ⚠ BREAKING CHANGES

* upgrade to eks 1.33 as well as al2023 instead of al2 ([#41](https://github.com/pelotech/terraform-foundation-aws-stack/issues/41))

### Features

* upgrade to eks 1.33 as well as al2023 instead of al2 ([#41](https://github.com/pelotech/terraform-foundation-aws-stack/issues/41)) ([27a097b](https://github.com/pelotech/terraform-foundation-aws-stack/commit/27a097b4d5947381dbb2431a2dd688a6e45c9a58))

## [2.0.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v1.4.0...v2.0.0) (2025-06-28)


### ⚠ BREAKING CHANGES

* upgrade the cluster to 1.32 as well as set the max pods to 110 ([#39](https://github.com/pelotech/terraform-foundation-aws-stack/issues/39))

### Features

* upgrade the cluster to 1.32 as well as set the max pods to 110 ([#39](https://github.com/pelotech/terraform-foundation-aws-stack/issues/39)) ([eaa8b38](https://github.com/pelotech/terraform-foundation-aws-stack/commit/eaa8b388bea929880ea67b1d4d6d46c566b15eab))

## [1.4.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v1.3.3...v1.4.0) (2025-06-22)


### Features

* add the ability to use fck-nat instead of the nat-gateway ([#36](https://github.com/pelotech/terraform-foundation-aws-stack/issues/36)) ([6821712](https://github.com/pelotech/terraform-foundation-aws-stack/commit/6821712c05aa9bc5939cadfd0f101375b0558d31))


### Bug Fixes

* **deps:** update terraform terraform-aws-modules/eks/aws to v20.37.1 ([#34](https://github.com/pelotech/terraform-foundation-aws-stack/issues/34)) ([47d8105](https://github.com/pelotech/terraform-foundation-aws-stack/commit/47d81059b7fbdb14931d5674ab1619d372663854))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v4.11.0 ([#33](https://github.com/pelotech/terraform-foundation-aws-stack/issues/33)) ([5e8c509](https://github.com/pelotech/terraform-foundation-aws-stack/commit/5e8c509eeeb17d5cf6e80047498b6336c01df38b))

## [1.3.3](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v1.3.2...v1.3.3) (2025-06-10)


### Bug Fixes

* **deps:** update terraform terraform-aws-modules/eks/aws to v20.37.0 ([#32](https://github.com/pelotech/terraform-foundation-aws-stack/issues/32)) ([255dc48](https://github.com/pelotech/terraform-foundation-aws-stack/commit/255dc4894212c4f2e9db6f7aeb5ec3af841b60ca))
* **deps:** update terraform terraform-aws-modules/iam/aws to v5.58.0 ([#31](https://github.com/pelotech/terraform-foundation-aws-stack/issues/31)) ([09503b5](https://github.com/pelotech/terraform-foundation-aws-stack/commit/09503b5a5218be1d4ef0f735d9d7a4bf3281a512))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v4.10.1 ([#29](https://github.com/pelotech/terraform-foundation-aws-stack/issues/29)) ([b090590](https://github.com/pelotech/terraform-foundation-aws-stack/commit/b0905909fd89aa08240adf0c579cc479419acdc1))
* **deps:** update tflint plugin terraform-linters/tflint-ruleset-aws to v0.40.0 ([#28](https://github.com/pelotech/terraform-foundation-aws-stack/issues/28)) ([ca09c8b](https://github.com/pelotech/terraform-foundation-aws-stack/commit/ca09c8bac64fd80c26b2c531fa7c37b283862070))

## [1.3.2](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v1.3.1...v1.3.2) (2025-05-21)


### Bug Fixes

* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v4.9.0 ([#26](https://github.com/pelotech/terraform-foundation-aws-stack/issues/26)) ([cfda7e5](https://github.com/pelotech/terraform-foundation-aws-stack/commit/cfda7e56350686ddff75bbbb5bfb83e18b0e22dc))

## [1.3.1](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v1.3.0...v1.3.1) (2025-05-09)


### Bug Fixes

* add outputs to support out of band IRSA configuration and update docs ([7d310bc](https://github.com/pelotech/terraform-foundation-aws-stack/commit/7d310bc1bd6f9d1e58736ef8c9dd94ae55fb1777))

## [1.3.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v1.2.1...v1.3.0) (2025-05-03)


### Features

* add configuration of eks version and ability to use existing VPC for cluster ([#23](https://github.com/pelotech/terraform-foundation-aws-stack/issues/23)) ([5db66fc](https://github.com/pelotech/terraform-foundation-aws-stack/commit/5db66fcf142e63a2d57827174f515e2bf354458c))

## [1.2.1](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v1.2.0...v1.2.1) (2025-05-03)


### Bug Fixes

* **deps:** update terraform terraform-aws-modules/eks/aws to v20.36.0 ([#18](https://github.com/pelotech/terraform-foundation-aws-stack/issues/18)) ([d352417](https://github.com/pelotech/terraform-foundation-aws-stack/commit/d352417a4d519adfe1fcb81cce76b6036eaab936))
* **deps:** update terraform terraform-aws-modules/iam/aws to v5.55.0 ([#16](https://github.com/pelotech/terraform-foundation-aws-stack/issues/16)) ([5559554](https://github.com/pelotech/terraform-foundation-aws-stack/commit/5559554bd0eeed2f37f1d0d5de7e04eb09d30d24))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v4.7.0 ([#17](https://github.com/pelotech/terraform-foundation-aws-stack/issues/17)) ([76de152](https://github.com/pelotech/terraform-foundation-aws-stack/commit/76de1523fb8ac7fbc0fa9ef8569179a8fb6f4853))
* **deps:** update terraform terraform-aws-modules/s3-bucket/aws to v4.8.0 ([#22](https://github.com/pelotech/terraform-foundation-aws-stack/issues/22)) ([2e57c23](https://github.com/pelotech/terraform-foundation-aws-stack/commit/2e57c23e07e61c15993260190d5ad6e731803d3e))
* **deps:** update terraform terraform-aws-modules/vpc/aws to v5.21.0 ([#19](https://github.com/pelotech/terraform-foundation-aws-stack/issues/19)) ([7a9d782](https://github.com/pelotech/terraform-foundation-aws-stack/commit/7a9d782e7ef0bd524667ac102639c80d33c0af02))
* **deps:** update tflint plugin terraform-linters/tflint-ruleset-aws to v0.39.0 ([#21](https://github.com/pelotech/terraform-foundation-aws-stack/issues/21)) ([9233bb6](https://github.com/pelotech/terraform-foundation-aws-stack/commit/9233bb6e3a457be0ff4cfcf66e172c7a2d340dbe))

## [1.2.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v1.1.0...v1.2.0) (2025-02-11)


### Features

* never version with updated eks/vpc deps. This may have breaking changes however it's unlikely ([16ccc32](https://github.com/pelotech/terraform-foundation-aws-stack/commit/16ccc3274f07208ba28b7ac933f262b7e1b35080))

## [1.1.0](https://github.com/pelotech/terraform-foundation-aws-stack/compare/v1.0.2...v1.1.0) (2025-02-11)


### Features

* update to use release-please ([#8](https://github.com/pelotech/terraform-foundation-aws-stack/issues/8)) ([fd63b8e](https://github.com/pelotech/terraform-foundation-aws-stack/commit/fd63b8e85c6cb1dbc2889e4bc42ec379aea613d3))
