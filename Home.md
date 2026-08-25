AWS Resource Viewer (v1) is a single-page web app that gives you a fast, visual inventory of the AWS resources in an account.

It runs locally, uses the AWS CLI profiles you already have, and discovers resources through AWS Resource Explorer rather than calling dozens of per-service list APIs.

- **Uses your existing AWS CLI profiles.** Pick one in the settings drawer. No
  sign-in, no identity provider, no access keys to paste, nothing to deploy to
  your account.
- **Nothing loads until you choose a profile.** The app has no implicit
  credentials and makes no AWS call before you select one.
- **Compare two regions side by side.** One account at a time, up to two
  regions, one panel each. Every panel header names the account id it is showing.
- **Broad discovery.** Resource Explorer surfaces ~90 resource types (IAM, VPC,
  CloudWatch, Lambda, S3, and more) - far beyond a hand-written fetcher list.
- **Search by name.** Filter discovered resources by name to quickly find what
  you are looking for across all panels.
- **Search by AWS tags.** Filter resources by tag key, tag value, or both to
  locate resources by cost center, environment, team, or any tagging convention
  you use.
- **Export snapshot.** Save the current inventory to a JSON file for
  record-keeping, offline analysis, or sharing with teammates.
- **Compare snapshots.** Load two previously exported snapshots and see what was
  added, removed, or changed between them - useful for drift detection and
  change review.
- **View resource dependencies.** Visualize resource dependencies
  for EC2, Lambda, RDS, ECS, and EKS resources.  
- **On-demand detail.** Click any resource to fetch its details lazily.
- **Extensible for what Resource Explorer doesn't index yet.** Drop a file in
  `lib/supplemental-sources/` to track a resource type before Resource
  Explorer supports it.
- **Official AWS icons**, vendored locally (no third-party CDN).
- **Light/dark theme**, toggled from the top nav and remembered per browser.
- **Runs anywhere Node does.** Windows, macOS and Linux, no shell utilities
  required.

<img width="612" height="361" alt="aws-resource-viewer-snapshot-1-small" src="https://github.com/user-attachments/assets/240aae7f-a4a9-40fc-878d-2195eb39dcbe" />
<img width="616" height="361" alt="aws-resource-viewer-snapshot-2-small" src="https://github.com/user-attachments/assets/d1fd1ba9-526d-47ad-91d8-47be5d3f58b3" />
<img width="614" height="360" alt="aws-resource-viewer-snapshot-3-small" src="https://github.com/user-attachments/assets/2b847cd2-d3dc-4a2e-82e8-5d179c484996" />

