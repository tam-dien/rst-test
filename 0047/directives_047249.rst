.. file-id: 47249
.. generated: 2025-11-06T03:45:09.628340Z

Directive Stress Suite
======================

.. code-block:: bash

    echo hello
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: json

    { "k": "v" }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_99.png
    :align: center
    :width: 75%

    Sample caption.

.. separator: 5

.. figure:: /images/fig_57.png
    :align: right
    :width: 50%

    Test only.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_56.png
    :align: left
    :width: 240px

    Performance case.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. admonition:: Important

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. code-block:: python

    print('hello')
.. figure:: /images/fig_35.png
    :align: right
    :width: 120px

    Performance case.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 1

.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_15.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.

.. separator: 6

.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 480px
.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 120px

.. separator: 1

.. figure:: /images/fig_31.png
    :align: right
    :width: 120px

    Demo figure.
.. image:: /images/example_6.png
    :alt: icon
    :align: right
    :width: 240px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. code-block:: bash

    echo hello
.. figure:: /images/fig_18.png
    :align: center
    :width: 75%

    Caption with *emphasis*.
.. figure:: /images/fig_61.png
    :align: center
    :width: 50%

    Test only.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_36.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: yaml

    key: value
.. code-block:: toml

    a = 1
b = 2
.. code-block:: python

    print('hello')
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
