.. file-id: 7671
.. generated: 2025-11-06T03:45:02.352950Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 240px
.. code-block:: json

    { "k": "v" }

.. separator: 3

.. figure:: /images/fig_82.png
    :align: center
    :width: 120px

    Caption with *emphasis*.
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_88.png
    :align: left
    :width: 480px

    Performance case.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_5.png
    :alt: icon
    :align: right
    :width: 240px
.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 50%
.. image:: /images/example_5.png
    :alt: icon
    :align: right
    :width: 120px

.. separator: 2

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_33.png
    :align: center
    :width: 75%

    Demo figure.

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_52.png
    :align: left
    :width: 120px

    Sample caption.
.. figure:: /images/fig_38.png
    :align: right
    :width: 480px

    Caption with *emphasis*.

.. separator: 5

.. figure:: /images/fig_37.png
    :align: left
    :width: 75%

    Caption with *emphasis*.

.. separator: 7

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. figure:: /images/fig_71.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.
.. code-block:: toml

    a = 1
b = 2
.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_36.png
    :align: left
    :width: 75%

    Sample caption.
.. code-block:: yaml

    key: value
.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_86.png
    :align: right
    :width: 75%

    Performance case.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: yaml

    key: value
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_4.png
    :alt: figure
    :align: center
    :width: 75%
.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. figure:: /images/fig_25.png
    :align: center
    :width: 120px

    Test only.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
