The essence of capitalism is competition, yet for businesses and organizations that provide product, services or information that are independent of each other (orthogonal), it should be possible to arrange them in such a manner so as to allow them to cooperate. Therefore:

1. Non-competing business can cooperate.
2. Cooperation can occur through clusters.
3. A cluster can contain a half a dozen non-competing businesses (NCBs). 
4. This cluster can then operate more efficiently than each business could alone due to specialization.
5. The community model developed already could serve as a template for these clusters.
6. The cluster should be restricted geographically so that all members can easily meet face to face.
7. All businesses entering a cluster should be vetted.
8. Participation agreements should be agreed upon in advance, so that, if any one business does not uphold this agreement, they agree to leave.
9. Participation should be conditional on activity (attending a meeting, posting or commenting in a forum) and that activity should be positive in nature (solving a problem, improving efficiency, safety or security for the group).
10. Participation should be conditional on respect. Members respect each other and the other businesses in the cluster.
11. Participation should be conditional on the overall goal of sustainability in the closed loop system that comprises our planet.
12. Defined time marks should be set and agreed upon in advance for renewal of participation. In the early phases, this time period can be shorter. However, overall, a general time frame for renewal could be set at five years. If the business does not renew their membership within that time, then they will have agreed in advance to have moved on.
13. A business member in the cluster will agree not to interfere (actively or passively) with the activities or other businesses in the cluster.
14. As each business in the cluster is distinct, it will be expected that they will be physically located in a building that is separate from the other businesses in the cluster. In this way, members can operate freely within that business, while not having to cross paths with members in the other businesses in the cluster, while on duty and working.
15. To sum, the principles of developing classes in programming can be inherited for developing the distinction of each business within the cluster. They are loosely coupled, and support each other through their public "API". This allows them the freedom to change structure internally, as long as they still provide their publicly available services as stated.

## Example

Each business can enhance its product or service through a website. However, understanding the technicalities of operating a website efficiently, securely and safely requires considerable effort. Consider the following quote from the Apache [documentation](https://httpd.apache.org/docs/2.4/howto/htaccess.html):

> In the case of RewriteRule directives, in .htaccess context these regular expressions must be re-compiled with every request to the directory, whereas in main server configuration context they are compiled once and cached. Additionally, the rules themselves are more complicated, as one must work around the restrictions that come with per-directory context and mod_rewrite. Consult the Rewrite Guide for more detail on this subject.

> The second consideration is one of security. You are permitting users to modify server configuration, which may result in changes over which you have no control. Carefully consider whether you want to give your users this privilege. Note also that giving users less privileges than they need will lead to additional technical support requests. Make sure you clearly tell your users what level of privileges you have given them. Specifying exactly what you have set AllowOverride to, and pointing them to the relevant documentation, will save yourself a lot of confusion later. 

These two paragraphs are quite important. If given the weight they deserve, they should influence whether or not a business employs its own servers (thereby allowing them to place all rules in the server configuration) or use the most popular alternative; shared hosting (first paragraph). The second paragraph is where cooperating as a business cluster could enable businesses with a non-technical mindset to benefit from those that do. For the sentence, "Make sure you clearly tell your users what level of privileges you have given them.", most people would not know what to do with this. It takes an individual with a high degree of technical expertise in this area to interpret and implement that phrase correctly. 

In other words, these two paragraphs reveal that the vast majority of websites on the internet are very likely "doing it wrong", or at least are two orders of magnitude less efficient and less secure than they could be. To summarize, when there are no overrides allowed by individual website owners, their website cannot be hacked at the server level by injecting rules into the `.htaccess` file, because these rules would simply be ignored. Secondly, by parsing the directory rules only once and caching them, performance is increased by an order of magnitude, as every single directory in the website is not checked for an .htaccess file on every single page load. This difference alone is worth pondering for a few seconds. 