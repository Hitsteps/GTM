# Hitsteps Analytics Google Tag Manager Template

This repository package contains the Hitsteps Analytics tag template for Google Tag Manager.

The template accepts the full Hitsteps API code, removes the final 5 authentication characters, and loads the existing Hitsteps tracking script from:

```text
https://hitsteps.dev/code?code=YOUR_PUBLIC_SITE_CODE
```

## Usage

1. Open Google Tag Manager.
2. Go to Templates.
3. Add the template from the Community Template Gallery: Hitsteps Analytics is listed there, so in Templates you can search the gallery and add it to your workspace without a file. To work from a local copy instead, import `template.tpl` from this repository.
4. Create a new tag using the Hitsteps Analytics template.
5. Paste the Hitsteps API code for the site.
6. Fire the tag on All Pages and publish the container.

Only the first 32 hexadecimal characters are sent to the website as the public site code. The private 5-character authentication suffix is omitted.

## Verify the first visit

Publishing the container starts collection. Confirm that a visit was recorded:

1. In Google Tag Manager Preview, check that the Hitsteps tag fires on a page view. A tag firing in Preview is not yet a visit recorded by Hitsteps.
2. Open your published site in a private window or on a phone, where your own visits are not excluded. Loading the tracking script alone does not confirm a visit.
3. If you signed up directly with Hitsteps, check the tracking code page within seven days of signup. “First visit recorded” confirms that Hitsteps counted a visit.
4. To open the full dashboard, choose a plan and confirm your card to start your trial.
5. Already have dashboard access? Look for your visit on the live dashboard.

The full install guide and troubleshooting are at https://www.hitsteps.com/plugin/?type=googletagmanager.

## Community Template Gallery Submission

The standalone public GitHub repository for this template is:

```text
https://github.com/Hitsteps/GTM
```

Google expects these files at the repository root:

- `template.tpl`
- `metadata.yaml`
- `LICENSE`
- `README.md`

Published template version SHAs are recorded in `metadata.yaml`. To submit it, open the Google Tag Manager Community Template Gallery, choose Submit Template, and provide the GitHub repository URL above.

## License

Apache License 2.0.
