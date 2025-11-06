.. file-id: 4062
.. generated: 2025-11-06T03:45:01.704416Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_7.png
    :alt: diagram
    :align: right
    :width: 240px
.. code-block:: json

    { "k": "v" }
.. code-block:: toml

    a = 1
b = 2
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_16.png
    :align: right
    :width: 50%

    Sample caption.
.. code-block:: yaml

    key: value
.. image:: /images/example_5.png
    :alt: figure
    :align: right
    :width: 120px

.. separator: 2

.. image:: /images/example_7.png
    :alt: icon
    :align: left
    :width: 480px

.. separator: 3

.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_25.png
    :align: left
    :width: 50%

    Test only.
.. figure:: /images/fig_70.png
    :align: center
    :width: 75%

    Caption with :code:`inline`.

.. separator: 7

.. code-block:: python

    print('hello')
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 75%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_2.png
    :alt: figure
    :align: right
    :width: 75%
.. image:: /images/example_7.png
    :alt: figure
    :align: left
    :width: 120px
.. image:: /images/example_8.png
    :alt: figure
    :align: left
    :width: 480px
.. code-block:: bash

    echo hello
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Important

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.

.. separator: 6

.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 240px
.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 120px

.. separator: 8

.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 10

.. code-block:: bash

    echo hello
.. image:: /images/example_7.png
    :alt: figure
    :align: left
    :width: 480px

.. separator: 10

.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 50%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_4.png
    :alt: example
    :align: right
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. image:: /images/example_3.png
    :alt: icon
    :align: right
    :width: 120px
.. admonition:: Heads up
