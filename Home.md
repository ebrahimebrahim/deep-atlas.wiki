Welcome to the deep-atlas wiki!

The currently ongoing investigation is taking place in the notebook `deep_atlas_for_fixed_atlas_registration.ipynb`,
where I am trying to adapt the Deep Atlas methodology to work with a fixed atlas.

We want to do pairwise image registration while training, while the output product we are going to use is for fixed-atlas registration. The approach is to run our registrations _through_ the fixed atlas. We are currently working on modifying the deep atlas notebook to achieve this.

**Roadmap**:

- [x] Create downloader for SRI24 atlas and segmentation
- [x] Refactor a little to abstract the `reg_net` forward process, making it a pytorch module that uses a given fixed atlas as an intermediary for the pairwise registrations. Two images go in, the plain forward of `reg_net_base` is used twice. The output warping is the composite of the two warps.
- [x] Add loss terms based on [redacted].

At this point we saw poor registration results after training and doing a little bit of hyperparameter tuning.
Possible causes:
- The aspect ratio of the SRI24 atlas and the input images differ, so `reg_net` is being forced to learn aspect ratio changes
- OASIS-1 images are already affine-registered into a common space, but they differ from the atlas-space by a significant affine transform, so forcing `reg_net` to go through the atlas requires `reg_net` to learn affine registration in a "non-parametric" fashion. This usually doesn't work well, in my experience.
- The SRI24 atlas image is not well-cropped. That's because it's meant to match the space of the non-brain-stripped version which includes the entire head. Since the brain takes up a smaller portion of the image, resizing the atlas to match the dimensions of the input images (a necessary step for input into `reg_net`) results in a downsampled atlas. There's potentially a loss of some important details.

**Continued Roadmap**:
- [ ] Create ~~pairwise affine registration model~~ atlas registration model. ~~Train it on affine-augmented OASIS-1 data, but also throw in the sri24 atlas into training, sampling equally between SRI24 and OASIS during training.~~ Augment OASIS-1 data with random affine transformations. This way we know the perfect matrix for affine registration, based on the inverse of the randomly generated matrix and based on the affine transform that connects our image space to SRI24 space. Train a model that takes one of these images as input and produces the known perfect affine transform.
- [x] At the beginning of our modded deepatlas, when we load the SRI24 atlas we manually zoom-crop it so that the brain roughly fills the image space. Call this manually produced image "atlas" and call the original sri24 image "sri24". Keep the transformation and its inverse, so we can go back and forth between "atlas" and "sri24"
- [ ] Add the affine registration step to the beginning of our modded deepatlas pipeline, where the RegNet forward function affine-registers everything to "atlas" first. Train and hopefully have that work well.
- [ ] After all training steps, create a sri24 register-er, which does the following: It uses `reg_net_base` to get `u`, warps the image via `u` to register it to "atlas", and then applies the atlas-to-sri24 transform to give us the image registered to the sri24 atlas.
- [ ] Add performance metrics related to how well-aligned images are in SRI24 space.
- [ ] Train on OASIS and record the performance metrics. Get the same metrics for ANTS-based registration.
- [ ] Turn the modified tutorial notebook into a script. There should be commands for training and commands for inference.