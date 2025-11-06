.. file-id: 36957
.. generated: 2025-11-06T03:45:07.734153Z

Directive Stress Suite
======================

.. code-block:: json

    { "k": "v" }
.. image:: /images/example_8.png
    :alt: icon
    :align: right
    :width: 480px
.. figure:: /images/fig_25.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_8.png
    :alt: icon
    :align: right
    :width: 480px
.. code-block:: toml

    a = 1
b = 2
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 240px
.. figure:: /images/fig_95.png
    :align: center
    :width: 75%

    Demo figure.

.. separator: 10

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_1.png
    :alt: figure
    :align: center
    :width: 50%

.. separator: 3

.. figure:: /images/fig_72.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 5

.. figure:: /images/fig_94.png
    :align: center
    :width: 50%

    Demo figure.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_51.png
    :align: right
    :width: 120px

    Sample caption.

.. separator: 3

.. code-block:: python

    print('hello')
.. image:: /images/example_3.png
    :alt: example
    :align: center
    :width: 50%
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 480px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_53.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')
.. note::

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 8

.. figure:: /images/fig_48.png
    :align: left
    :width: 50%

    Demo figure.
.. figure:: /images/fig_37.png
    :align: right
    :width: 120px

    Sample caption.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_68.png
    :align: right
    :width: 50%

    Performance case.
.. code-block:: yaml

    key: value

.. separator: 6

.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_38.png
    :align: left
    :width: 120px

    Test only.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
