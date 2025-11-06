.. file-id: 34195
.. generated: 2025-11-06T03:45:07.280193Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_36.png
    :align: right
    :width: 120px

    Demo figure.

.. separator: 4

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 1

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 240px

.. separator: 7

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_75.png
    :align: right
    :width: 120px

    Test only.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 75%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_8.png
    :alt: icon
    :align: right
    :width: 120px

.. separator: 5

.. image:: /images/example_7.png
    :alt: icon
    :align: left
    :width: 120px
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 1

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 4

.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 9

.. admonition:: FYI

    Curabitur sodales ligula in libero.

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 5

.. image:: /images/example_7.png
    :alt: figure
    :align: left
    :width: 480px
.. image:: /images/example_3.png
    :alt: figure
    :align: center
    :width: 120px
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: yaml

    key: value
.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 75%

.. separator: 10

.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 240px
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

